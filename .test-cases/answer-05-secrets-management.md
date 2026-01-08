# Grafana Secrets Management Architecture

## Executive Summary

Grafana implements a sophisticated multi-layered secrets management architecture that provides envelope encryption, key rotation, and secure distribution of sensitive data to plugins. The system is built around several key components:

**Core Architecture**: The secrets management system centers on the `secrets.Service` interface (`/pkg/services/secrets/secrets.go`) which provides envelope encryption capabilities. Envelope encryption works by generating Data Encryption Keys (DEKs) to encrypt actual secrets, then encrypting those DEKs using Key Encryption Keys (KEKs) provided by KMS providers. This approach allows for efficient key rotation without re-encrypting all secrets.

**KMS Provider System**: The `/pkg/services/kmsproviders/` package implements a pluggable KMS provider system. The default provider (`secretKey.v1`) uses Grafana's configured `secret_key` for encrypting DEKs. Enterprise deployments can plug in external KMS providers (AWS KMS, Azure Key Vault, HashiCorp Vault) for enhanced security.

**Secrets KV Store**: The `/pkg/services/secrets/kvstore/` provides a key-value store abstraction for encrypted secrets, used primarily for datasource credentials. It encrypts values using the secrets service before storage and decrypts on retrieval with an in-memory cache for performance.

**Unified Storage (New)**: The `/pkg/storage/secret/` layer introduces a Kubernetes-native approach with `SecureValue` and `Keeper` resources. This new architecture supports external secret managers through a "keeper" abstraction, version control for secrets, and fine-grained access control through "decrypters" lists.

**Datasource Security**: Datasource credentials (`SecureJsonData`) are encrypted using the secrets service and stored in both the database and a dedicated secrets KV store. When passing credentials to plugins, they are decrypted just-in-time and provided via `DecryptedSecureJSONData` in the plugin context.

**OAuth Token Handling**: OAuth tokens (`/pkg/services/oauthtoken/`) are stored in the `user_auth` and `user_external_session` tables with encryption applied via the secrets migrator. Token refresh is managed through server locks to prevent race conditions.

**Key Rotation and Migration**: The `/pkg/services/secrets/migrator/` implements comprehensive re-encryption and rollback capabilities for all encrypted data across multiple tables, including datasources, OAuth tokens, alerting configurations, and SSO settings.

**Plugin Secret Distribution**: Plugins receive decrypted secrets through the `backend.DataSourceInstanceSettings.DecryptedSecureJSONData` field and `backend.AppInstanceSettings.DecryptedSecureJSONData`. Decryption happens at the Grafana boundary, never exposing encrypted data to plugins.

---

## Detailed Architecture

### 1. Envelope Encryption Service

The core encryption service is implemented in `/pkg/services/secrets/manager/manager.go` (lines 38-589).

#### Service Structure

```go
// /pkg/services/secrets/manager/manager.go:38-56
type SecretsService struct {
    tracer     tracing.Tracer
    store      secrets.Store
    enc        encryption.Internal
    cfg        *setting.Cfg
    features   featuremgmt.FeatureToggles
    usageStats usagestats.Service

    mtx          sync.Mutex
    dataKeyCache *dataKeyCache

    pOnce               sync.Once
    providers           map[secrets.ProviderID]secrets.Provider
    kmsProvidersService kmsproviders.Service

    currentProviderID secrets.ProviderID
    log log.Logger
}
```

#### Encryption Flow

The encryption process (`Encrypt` method, lines 166-213):

1. Check if envelope encryption is enabled (via feature flag)
2. Generate or retrieve a Data Encryption Key (DEK) for the given scope/label
3. Encrypt the payload using the DEK via the internal encryption service
4. Prepend the DEK identifier to the ciphertext (base64 encoded)

```go
// Encrypted format: #<base64-encoded-key-id>#<encrypted-data>
prefix := make([]byte, b64.EncodedLen(len(id))+2)
b64.Encode(prefix[1:], []byte(id))
prefix[0] = keyIdDelimiter
prefix[len(prefix)-1] = keyIdDelimiter
```

#### DEK Management

Data keys are managed through the `currentDataKey` method (lines 218-239):

1. Try to fetch an existing DEK from cache by label
2. If not in cache, query the database
3. If no DEK exists, generate a new 16-byte random key
4. Encrypt the DEK using the current KMS provider
5. Store in database and cache

```go
// /pkg/services/secrets/manager/manager.go:277-314
func (s *SecretsService) newDataKey(ctx context.Context, label string, scope string) (string, []byte, error) {
    // 1. Create new 16-byte random data key
    dataKey, err := newRandomDataKey()

    // 2. Encrypt with KMS provider
    encrypted, err := provider.Encrypt(ctx, dataKey)

    // 3. Store in database
    dbDataKey := secrets.DataKey{
        Active:        true,
        Id:            id,
        Provider:      s.currentProviderID,
        EncryptedData: encrypted,
        Label:         label,
        Scope:         scope,
    }
    err = s.store.CreateDataKey(ctx, &dbDataKey)
}
```

### 2. KMS Providers System

Located in `/pkg/services/kmsproviders/`, this implements pluggable key management.

#### Provider Interface

```go
// /pkg/services/secrets/secrets.go:49-52
type Provider interface {
    Encrypt(ctx context.Context, blob []byte) ([]byte, error)
    Decrypt(ctx context.Context, blob []byte) ([]byte, error)
}
```

#### Default Grafana Provider

```go
// /pkg/services/kmsproviders/defaultprovider/grafana_provider.go:16-31
type grafanaProvider struct {
    cfg        *setting.Cfg
    encryption encryption.Internal
}

func (p grafanaProvider) Encrypt(ctx context.Context, blob []byte) ([]byte, error) {
    key := p.cfg.SectionWithEnvOverrides("security").Key("secret_key").Value()
    return p.encryption.Encrypt(ctx, blob, key)
}

func (p grafanaProvider) Decrypt(ctx context.Context, blob []byte) ([]byte, error) {
    key := p.cfg.SectionWithEnvOverrides("security").Key("secret_key").Value()
    return p.encryption.Decrypt(ctx, blob, key)
}
```

#### Provider Registration

```go
// /pkg/services/kmsproviders/osskmsproviders/osskmsproviders.go:26-30
func (s Service) Provide() (map[secrets.ProviderID]secrets.Provider, error) {
    return map[secrets.ProviderID]secrets.Provider{
        kmsproviders.Default: grafana.New(s.cfg, s.enc),
    }, nil
}
```

### 3. Secrets KV Store

The `/pkg/services/secrets/kvstore/` provides encrypted key-value storage.

#### Storage Model

```go
// /pkg/services/secrets/kvstore/model.go:8-25
type Item struct {
    Id        int64
    OrgId     *int64
    Namespace *string
    Type      *string
    Value     string  // Base64-encoded encrypted value

    Created time.Time
    Updated time.Time
}

func (i *Item) TableName() string {
    return "secrets"
}
```

#### Encryption on Set

```go
// /pkg/services/secrets/kvstore/sql.go:82-88
func (kv *SecretsKVStoreSQL) Set(ctx context.Context, orgId int64, namespace string, typ string, value string) error {
    encryptedValue, err := kv.secretsService.Encrypt(ctx, []byte(value), secrets.WithoutScope())
    if err != nil {
        return err
    }
    encodedValue := b64.EncodeToString(encryptedValue)
    // ... store in database
}
```

#### Decryption with Caching

```go
// /pkg/services/secrets/kvstore/sql.go:243-269
func (kv *SecretsKVStoreSQL) getDecryptedValue(ctx context.Context, item Item) ([]byte, error) {
    kv.decryptionCache.Lock()
    defer kv.decryptionCache.Unlock()

    // Check cache first
    if cache, ok := kv.decryptionCache.cache[item.Id]; ok && item.Updated.Equal(cache.updated) {
        return []byte(cache.value), err
    }

    decodedValue, err := b64.DecodeString(item.Value)
    decryptedValue, err := kv.secretsService.Decrypt(ctx, decodedValue)

    // Cache decrypted value
    kv.decryptionCache.cache[item.Id] = cachedDecrypted{
        updated: item.Updated,
        value:   string(decryptedValue),
    }
    return decryptedValue, err
}
```

### 4. Key Rotation and Migration

The `/pkg/services/secrets/migrator/` handles rotation across all encrypted data.

#### Supported Secret Types

```go
// /pkg/services/secrets/migrator/migrator.go:39-57
rotators := []SecretsRotator{
    simpleSecret{tableName: "dashboard_snapshot", columnName: "dashboard_encrypted"},
    b64Secret{simpleSecret: simpleSecret{tableName: "user_auth", columnName: "o_auth_access_token"}, encoding: base64.StdEncoding},
    b64Secret{simpleSecret: simpleSecret{tableName: "user_auth", columnName: "o_auth_refresh_token"}, encoding: base64.StdEncoding},
    b64Secret{simpleSecret: simpleSecret{tableName: "user_auth", columnName: "o_auth_id_token"}, encoding: base64.StdEncoding},
    b64Secret{simpleSecret: simpleSecret{tableName: "secrets", columnName: "value"}, hasUpdatedColumn: true, encoding: base64.RawStdEncoding},
    jsonSecret{tableName: "data_source"},
    jsonSecret{tableName: "plugin_setting"},
    b64Secret{simpleSecret: simpleSecret{tableName: "signing_key", columnName: "private_key"}, encoding: base64.RawStdEncoding},
    alertingSecret{},
    ssoSettingsSecret{},
    b64Secret{simpleSecret: simpleSecret{tableName: "user_external_session", columnName: "access_token"}, encoding: base64.StdEncoding},
    // ... more session tokens
    provisioningSecrets{},
}
```

#### Re-encryption Process

```go
// /pkg/services/secrets/migrator/reencrypt.go:149-210
func (s jsonSecret) ReEncrypt(ctx context.Context, secretsSrv *manager.SecretsService, sqlStore db.DB) bool {
    // For datasources and plugin settings with SecureJsonData
    for _, row := range rows {
        err := sqlStore.InTransaction(ctx, func(ctx context.Context) error {
            // 1. Decrypt with current DEK
            decrypted, err := secretsSrv.DecryptJsonData(ctx, row.SecureJsonData)

            // 2. Re-encrypt with new DEK
            toUpdate.SecureJsonData, err = secretsSrv.EncryptJsonData(ctx, decrypted, secrets.WithoutScope())

            // 3. Update database
            sess.Table(s.tableName).Where("id = ?", row.Id).Update(toUpdate)
            return nil
        })
    }
}
```

#### DEK Re-encryption

```go
// /pkg/services/secrets/database/database.go:130-204
func (ss *SecretsStoreImpl) ReEncryptDataKeys(
    ctx context.Context,
    providers map[secrets.ProviderID]secrets.Provider,
    currProvider secrets.ProviderID,
) error {
    for _, k := range keys {
        // 1. Decrypt DEK with original provider
        decrypted, err := provider.Decrypt(ctx, k.EncryptedData)

        // 2. Re-encrypt with current provider
        k.Provider = currProvider
        k.EncryptedData, err = providers[currProvider].Encrypt(ctx, decrypted)

        // 3. Update database
        sess.Table(ss.table).Where("name = ?", k.Id).Update(k)
    }
}
```

### 5. Datasource Secure JSON Data

Datasource credentials flow through `/pkg/services/datasources/service/datasource.go`.

#### Encryption on Create/Update

```go
// /pkg/services/datasources/service/datasource.go:267-284
err = s.db.InTransaction(ctx, func(ctx context.Context) error {
    cmd.EncryptedSecureJsonData = make(map[string][]byte)
    cmd.EncryptedSecureJsonData, err = s.SecretsService.EncryptJsonData(ctx, cmd.SecureJsonData, secrets.WithoutScope())

    // Also store in secrets KV store
    cmd.UpdateSecretFn = func() error {
        secret, err := json.Marshal(cmd.SecureJsonData)
        return s.SecretsStore.Set(ctx, cmd.OrgID, cmd.Name, kvstore.DataSourceSecretType, string(secret))
    }

    dataSource, err = s.SQLStore.AddDataSource(ctx, cmd)
})
```

#### Decryption for Access

```go
// /pkg/services/datasources/service/datasource.go:630-664
func (s *Service) DecryptedValues(ctx context.Context, ds *datasources.DataSource) (map[string]string, error) {
    decryptedValues := make(map[string]string)

    // Try secrets KV store first (new path)
    secret, exist, err := s.SecretsStore.Get(ctx, ds.OrgID, ds.Name, kvstore.DataSourceSecretType)
    if exist {
        err = json.Unmarshal([]byte(secret), &decryptedValues)
    }

    // Fall back to legacy encryption in SecureJsonData column
    if !exist || err != nil {
        decryptedValues, err = s.decryptLegacySecrets(ctx, ds)
    }
    return decryptedValues, nil
}

func (s *Service) decryptLegacySecrets(ctx context.Context, ds *datasources.DataSource) (map[string]string, error) {
    secureJsonData := make(map[string]string)
    for k, v := range ds.SecureJsonData {
        decrypted, err := s.SecretsService.Decrypt(ctx, v)
        secureJsonData[k] = string(decrypted)
    }
    return secureJsonData, nil
}
```

### 6. Plugin Secrets Distribution

Secrets are passed to plugins through the plugin context system.

#### Plugin Context Provider

```go
// /pkg/services/pluginsintegration/plugincontext/plugincontext.go:79-94
func (p *Provider) GetWithDataSource(ctx context.Context, pluginID string, user identity.Requester, ds *datasources.DataSource) (backend.PluginContext, error) {
    pCtx := p.GetBasePluginContext(ctx, plugin, user)

    datasourceSettings, err := adapters.ModelToInstanceSettings(ds, p.decryptSecureJsonDataFn(ctx))
    pCtx.DataSourceInstanceSettings = datasourceSettings

    return pCtx, nil
}

func (p *Provider) decryptSecureJsonDataFn(ctx context.Context) func(ds *datasources.DataSource) (map[string]string, error) {
    return func(ds *datasources.DataSource) (map[string]string, error) {
        return p.dataSourceService.DecryptedValues(ctx, ds)
    }
}
```

#### Adapter Conversion

```go
// /pkg/services/pluginsintegration/adapters/adapters.go:15-45
func ModelToInstanceSettings(ds *datasources.DataSource, decryptFn func(ds *datasources.DataSource) (map[string]string, error),
) (*backend.DataSourceInstanceSettings, error) {
    decrypted, err := decryptFn(ds)

    return &backend.DataSourceInstanceSettings{
        Type:                    ds.Type,
        ID:                      ds.ID,
        Name:                    ds.Name,
        URL:                     ds.URL,
        JSONData:                jsonDataBytes,
        DecryptedSecureJSONData: decrypted,  // Plaintext secrets passed to plugin
        // ...
    }, err
}
```

### 7. New Unified Storage System

The `/pkg/storage/secret/` introduces Kubernetes-style secret management.

#### SecureValue Model

```go
// /pkg/storage/secret/metadata/secure_value_model.go:18-44
type secureValueDB struct {
    GUID        string
    Name        string
    Namespace   string
    Annotations string
    Labels      string
    Created     int64
    CreatedBy   string
    Updated     int64
    UpdatedBy   string

    Active  bool
    Version int64

    Description string
    Keeper      sql.NullString  // Which keeper stores this secret
    Decrypters  sql.NullString  // JSON array of authorized decrypters
    Ref         sql.NullString  // External reference (for external keepers)
    ExternalID  string          // ID in external keeper
}
```

#### Encrypted Value Storage

```go
// /pkg/storage/secret/encryption/encrypted_value_model.go:5-17
type EncryptedValue struct {
    Namespace     string
    Name          string
    Version       int64
    DataKeyID     string    // Reference to DEK
    EncryptedData []byte    // Actual encrypted secret
    Created       int64
    Updated       int64
}
```

#### Keeper Configuration

```go
// /pkg/storage/secret/metadata/keeper_store.go:580-625
func (s *keeperMetadataStorage) GetKeeperConfig(ctx context.Context, namespace string, name string, opts contracts.ReadOpts) (_ secretv1beta1.KeeperConfig, getErr error) {
    // System keeper uses internal encryption
    if name == contracts.SystemKeeperName {
        return secretv1beta1.NewNamedKeeperConfig(contracts.SystemKeeperName, &secretv1beta1.SystemKeeperConfig{}), nil
    }

    // Load external keeper config from metadata store
    kp, err := s.read(ctx, namespace, name, opts)
    keeperConfig := parseKeeperConfigJson(kp.Name, secretv1beta1.KeeperType(kp.Type), kp.Payload)
    return keeperConfig, nil
}
```

#### Decrypt Authorization

```go
// /pkg/storage/secret/metadata/decrypt_store.go:60-162
func (s *decryptStorage) Decrypt(ctx context.Context, namespace xkube.Namespace, name string) (_ secretv1beta1.ExposedSecureValue, decryptErr error) {
    // 1. Verify authentication
    if _, ok := claims.AuthInfoFrom(ctx); !ok {
        return "", fmt.Errorf("no auth info in context (%w)", contracts.ErrDecryptNotAuthorized)
    }

    // 2. Read secure value metadata
    sv, err := s.secureValueMetadataStorage.Read(ctx, namespace, name, contracts.ReadOpts{})

    // 3. Check decrypter authorization
    decrypterIdentity, authorized, reason := s.decryptAuthorizer.Authorize(ctx, namespace, name, sv.Spec.Decrypters, sv.OwnerReferences)
    if !authorized {
        return "", fmt.Errorf("failed to authorize decryption (%w)", contracts.ErrDecryptNotAuthorized)
    }

    // 4. Get keeper configuration
    keeperConfig, err := s.keeperMetadataStorage.GetKeeperConfig(ctx, namespace.String(), sv.Status.Keeper, contracts.ReadOpts{})

    // 5. Decrypt via keeper
    keeper, err := s.keeperService.KeeperForConfig(keeperConfig)
    exposedValue, err := keeper.Expose(ctx, keeperConfig, namespace, name, sv.Status.Version)

    return exposedValue, nil
}
```

### 8. OAuth Token Encryption

OAuth tokens are encrypted as part of the migrator system and stored in dedicated tables.

#### Token Storage (user_auth table)

Encrypted fields managed by the migrator:
- `o_auth_access_token`
- `o_auth_refresh_token`
- `o_auth_token_type`
- `o_auth_id_token`

#### External Session Storage (user_external_session table)

```go
// /pkg/services/secrets/migrator/migrator.go:51-55
b64Secret{simpleSecret: simpleSecret{tableName: "user_external_session", columnName: "access_token"}, encoding: base64.StdEncoding},
b64Secret{simpleSecret: simpleSecret{tableName: "user_external_session", columnName: "id_token"}, encoding: base64.StdEncoding},
b64Secret{simpleSecret: simpleSecret{tableName: "user_external_session", columnName: "refresh_token"}, encoding: base64.StdEncoding},
```

---

## Architecture Diagrams

### Envelope Encryption Flow

```mermaid
flowchart TB
    subgraph Input
        P[Plaintext Secret]
    end

    subgraph SecretsService
        E1[Encrypt Method]
        DEK[Data Encryption Key<br/>16 bytes random]
        ENC[AES-CFB/GCM Encryption]
    end

    subgraph KMSProvider
        KEK[Key Encryption Key<br/>secret_key or external KMS]
        EDEK[Encrypted DEK]
    end

    subgraph Storage
        DKT[(data_keys table)]
        ST[(secrets/data_source tables)]
    end

    P --> E1
    E1 -->|Generate or retrieve| DEK
    DEK -->|Encrypt with KEK| KEK
    KEK -->|Store| EDEK
    EDEK -->|Save| DKT

    DEK -->|Encrypt payload| ENC
    ENC -->|Ciphertext with DEK ID prefix| ST

    style DEK fill:#f9f,stroke:#333
    style KEK fill:#bbf,stroke:#333
```

### Decryption Flow

```mermaid
flowchart TB
    subgraph Input
        CT[Ciphertext with DEK ID]
    end

    subgraph SecretsService
        D1[Decrypt Method]
        PARSE[Parse DEK ID from prefix]
        DEC[AES-CFB/GCM Decryption]
    end

    subgraph Cache
        DKC[Data Key Cache]
    end

    subgraph KMSProvider
        KEK[Key Encryption Key]
        DDEK[Decrypt DEK]
    end

    subgraph Storage
        DKT[(data_keys table)]
    end

    CT --> PARSE
    PARSE -->|DEK ID| D1
    D1 -->|Check cache| DKC
    DKC -->|Cache miss| DKT
    DKT -->|Encrypted DEK| DDEK
    DDEK -->|Use KEK| KEK
    KEK -->|Decrypted DEK| DKC
    DKC -->|DEK| DEC
    DEC -->|Plaintext| OUTPUT[Plaintext Secret]

    style DKC fill:#ffa,stroke:#333
```

### Plugin Secrets Distribution

```mermaid
flowchart LR
    subgraph Grafana
        DS[(DataSource<br/>SecureJsonData)]
        SS[SecretsService]
        KV[SecretsKVStore]
        PC[PluginContext<br/>Provider]
        AD[Adapters]
    end

    subgraph Plugin
        PSE[Plugin SDK<br/>DataSourceInstanceSettings]
        PH[Plugin Handler]
    end

    DS -->|Encrypted| SS
    DS -->|Encrypted JSON| KV
    KV -->|Decrypt| SS
    SS -->|Decrypted map| PC
    PC -->|Convert| AD
    AD -->|DecryptedSecureJSONData| PSE
    PSE -->|Plaintext credentials| PH

    style SS fill:#f9f,stroke:#333
    style PSE fill:#9f9,stroke:#333
```

### New Unified Storage Architecture

```mermaid
flowchart TB
    subgraph API["Kubernetes-style API"]
        SV[SecureValue Resource]
        KP[Keeper Resource]
    end

    subgraph Metadata["Metadata Storage"]
        SVM[(secure_value table)]
        KPM[(keeper table)]
    end

    subgraph Encryption["Encryption Storage"]
        EV[(encrypted_value table)]
        DK[(secret_data_key table)]
    end

    subgraph Keepers["Keeper Implementations"]
        SYS[SystemKeeper<br/>Internal Encryption]
        AWS[AWSKeeper<br/>AWS Secrets Manager]
        AZ[AzureKeeper<br/>Azure Key Vault]
        HC[HashiCorpKeeper<br/>Vault]
    end

    SV -->|Metadata| SVM
    SV -->|Keeper reference| KPM
    KP -->|Config| KPM

    SVM -->|Version + ExternalID| EV
    EV -->|DataKeyID| DK

    KPM -->|SystemKeeper| SYS
    KPM -->|AWS| AWS
    KPM -->|Azure| AZ
    KPM -->|HashiCorp| HC

    SYS -->|Internal DEKs| DK

    style SYS fill:#9f9,stroke:#333
    style AWS fill:#ff9,stroke:#333
    style AZ fill:#9ff,stroke:#333
    style HC fill:#f9f,stroke:#333
```

### Key Rotation Process

```mermaid
sequenceDiagram
    participant Admin
    participant Migrator
    participant SecretsService
    participant OldProvider as Old KMS Provider
    participant NewProvider as New KMS Provider
    participant DB as Database

    Admin->>Migrator: Trigger ReEncryptSecrets

    loop For each secret type
        Migrator->>DB: Fetch encrypted rows
        loop For each row
            Migrator->>SecretsService: Decrypt(ciphertext)
            SecretsService->>DB: Get DEK by ID
            SecretsService->>OldProvider: Decrypt DEK
            OldProvider-->>SecretsService: Plaintext DEK
            SecretsService-->>Migrator: Plaintext secret

            Migrator->>SecretsService: Encrypt(plaintext)
            SecretsService->>NewProvider: Encrypt new DEK
            NewProvider-->>SecretsService: Encrypted DEK
            SecretsService->>DB: Store new DEK
            SecretsService-->>Migrator: New ciphertext

            Migrator->>DB: Update row with new ciphertext
        end
    end

    Admin->>Migrator: Trigger ReEncryptDataKeys
    Migrator->>DB: Fetch all DEKs
    loop For each DEK
        Migrator->>OldProvider: Decrypt DEK
        OldProvider-->>Migrator: Plaintext DEK
        Migrator->>NewProvider: Encrypt DEK
        NewProvider-->>Migrator: New encrypted DEK
        Migrator->>DB: Update DEK record
    end
```

---

## Code References

| Component | File Path | Key Lines |
|-----------|-----------|-----------|
| Secrets Service Interface | `/pkg/services/secrets/secrets.go` | 10-88 |
| Secrets Service Implementation | `/pkg/services/secrets/manager/manager.go` | 38-589 |
| Data Key Types | `/pkg/services/secrets/types.go` | 8-37 |
| Data Key Database Store | `/pkg/services/secrets/database/database.go` | 14-204 |
| KMS Provider Interface | `/pkg/services/kmsproviders/kmsproviders.go` | 1-27 |
| Default Grafana Provider | `/pkg/services/kmsproviders/defaultprovider/grafana_provider.go` | 1-32 |
| OSS KMS Providers | `/pkg/services/kmsproviders/osskmsproviders/osskmsproviders.go` | 1-31 |
| Secrets KV Store Interface | `/pkg/services/secrets/kvstore/kvstore.go` | 17-77 |
| Secrets KV Store SQL | `/pkg/services/secrets/kvstore/sql.go` | 14-269 |
| KV Store Model | `/pkg/services/secrets/kvstore/model.go` | 1-35 |
| Migrator Service | `/pkg/services/secrets/migrator/migrator.go` | 16-177 |
| Re-encryption Logic | `/pkg/services/secrets/migrator/reencrypt.go` | 1-438 |
| Rollback Logic | `/pkg/services/secrets/migrator/rollback.go` | 1-352 |
| Encryption Internal Interface | `/pkg/services/encryption/encryption.go` | 1-48 |
| Encryption Service | `/pkg/services/encryption/service/service.go` | 1-251 |
| Datasource Models | `/pkg/services/datasources/models.go` | 45-77 |
| Datasource Service | `/pkg/services/datasources/service/datasource.go` | 41-1025 |
| Plugin Context Provider | `/pkg/services/pluginsintegration/plugincontext/plugincontext.go` | 1-190 |
| Plugin Adapters | `/pkg/services/pluginsintegration/adapters/adapters.go` | 1-60 |
| OAuth Token Service | `/pkg/services/oauthtoken/oauth_token.go` | 1-670 |
| Unified SecureValue Model | `/pkg/storage/secret/metadata/secure_value_model.go` | 1-260 |
| Unified SecureValue Store | `/pkg/storage/secret/metadata/secure_value_store.go` | 1-707 |
| Unified Keeper Store | `/pkg/storage/secret/metadata/keeper_store.go` | 1-729 |
| Unified Decrypt Store | `/pkg/storage/secret/metadata/decrypt_store.go` | 1-163 |
| Unified Encrypted Value Model | `/pkg/storage/secret/encryption/encrypted_value_model.go` | 1-17 |
| Unified Encrypted Value Store | `/pkg/storage/secret/encryption/encrypted_value_store.go` | 1-421 |
| Unified Data Key Store | `/pkg/storage/secret/encryption/data_key_store.go` | 1-409 |

---

## Security Considerations

1. **DEK Caching Safety**: The `cacheDataKey` method (lines 559-588 in manager.go) implements a "caution period" of 10 minutes before caching DEKs by label for encryption operations, preventing use of uncommitted DEKs.

2. **Provider Fallback**: The system maintains backward compatibility by normalizing legacy provider IDs (`secretKey` to `secretKey.v1`) in `/pkg/services/kmsproviders/kmsproviders.go:21-27`.

3. **Transaction Safety**: Encryption operations are explicitly warned against running within database transactions due to potential lock issues (comment on line 19-22 in secrets.go).

4. **Decrypter Authorization**: The new unified storage system implements fine-grained authorization through the `decrypters` field on SecureValue resources and the `DecryptAuthorizer` interface.

5. **Audit Logging**: Decrypt operations in the new system include comprehensive audit logging with decrypter identity tracking (lines 67-117 in decrypt_store.go).
