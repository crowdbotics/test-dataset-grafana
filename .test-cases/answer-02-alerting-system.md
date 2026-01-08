# Grafana Unified Alerting System (ngalert) - Architecture and Data Flow

## Executive Summary

Grafana's Unified Alerting system (ngalert) is a comprehensive, multi-tenant alerting platform that provides end-to-end alert rule definition, evaluation, state management, and notification delivery. The system is designed for high availability, supporting both single-instance and clustered deployments with state synchronization via Redis or Memberlist gossip protocols.

### Core Architecture

The ngalert system is composed of several interconnected subsystems:

1. **Rule Storage and Provisioning** - Alert rules are stored in the database with support for file-based provisioning, versioning, and multi-organization isolation.

2. **Scheduler** - A tick-based scheduler that manages rule evaluation timing with configurable jitter strategies to distribute load and prevent thundering herd problems.

3. **Evaluation Engine (eval package)** - Executes datasource queries through Server-Side Expressions (SSE) pipelines to evaluate alert conditions.

4. **State Manager** - Tracks alert instance states, managing transitions between Normal, Pending, Alerting, NoData, Error, and Recovering states.

5. **Historian Backends** - Records state transitions to various backends including Grafana Annotations, Loki, or Prometheus for historical analysis.

6. **Notifier/Alertmanager Integration** - A multi-organization Alertmanager implementation that handles alert routing, grouping, silencing, and notification delivery.

7. **Recording Rules** - Extends the alerting system to write query results as metrics to remote write endpoints.

8. **High Availability** - Supports clustering through Redis pub/sub or Memberlist gossip for state synchronization across instances.

### Key Design Principles

- **Multi-tenancy**: Complete organization isolation with per-org Alertmanager instances
- **Resilience**: Retry logic with exponential backoff for transient failures
- **Scalability**: Jitter-based evaluation distribution and state persistence optimization
- **Extensibility**: Pluggable historian backends and external Alertmanager support
- **Compatibility**: API-compatible with Prometheus Alertmanager

### Data Flow Overview

```
Rule Definition -> Scheduler -> Evaluator -> State Manager -> Alertmanager -> Notifications
                                    |              |
                               Datasources    Historian
```

---

## Detailed Architecture

### 1. Rule Storage and Provisioning Mechanisms

#### Storage Layer

Alert rules are persisted in the database through the `DBstore` implementation:

**File**: `/Users/csai/workspace/experiments/test-codebases/grafana-test/pkg/services/ngalert/store/alert_rule.go`

The store provides:
- CRUD operations for alert rules
- Version tracking for optimistic concurrency
- Query support for scheduling (fetching rules due for evaluation)
- Multi-organization isolation

**Key Storage Query** (lines 43-46):
```go
type RulesStore interface {
    GetAlertRulesKeysForScheduling(ctx context.Context) ([]ngmodels.AlertRuleKeyWithVersion, error)
    GetAlertRulesForScheduling(ctx context.Context, query *ngmodels.GetAlertRulesForSchedulingQuery) error
}
```

#### Provisioning Service

**File**: `/Users/csai/workspace/experiments/test-codebases/grafana-test/pkg/services/ngalert/provisioning/alert_rules.go`

The provisioning service handles:
- Validation of alert rule definitions
- Interval validation against base scheduler interval
- Quota enforcement
- Provenance tracking for file-provisioned rules

**Rule Validation** (lines 435-439 in ngalert.go):
```go
alertRuleService := provisioning.NewAlertRuleService(ng.store, ng.store, ng.folderService, ng.QuotaService, ng.store,
    int64(ng.Cfg.UnifiedAlerting.DefaultRuleEvaluationInterval.Seconds()),
    int64(ng.Cfg.UnifiedAlerting.BaseInterval.Seconds()),
    ng.Cfg.UnifiedAlerting.RulesPerRuleGroupLimit, ng.Log, ...)
```

#### Alert Rule Model

**File**: `/Users/csai/workspace/experiments/test-codebases/grafana-test/pkg/services/ngalert/models/alert_rule.go`

Key fields in the AlertRule model:
- `OrgID`: Organization isolation
- `UID`: Unique identifier within org
- `NamespaceUID`: Folder containing the rule
- `RuleGroup`: Grouping for co-evaluation
- `Data`: Query definitions (AlertQuery array)
- `Condition`: Reference to the condition expression
- `For`: Pending duration before alerting
- `NoDataState` / `ExecErrState`: Behavior configuration
- `IntervalSeconds`: Evaluation frequency

---

### 2. Scheduler - Alert Rule Evaluation

#### Core Scheduler

**File**: `/Users/csai/workspace/experiments/test-codebases/grafana-test/pkg/services/ngalert/schedule/schedule.go`

The scheduler is a tick-based system that:
1. Maintains a registry of active rule routines
2. Fetches schedulable rules from the database
3. Distributes rule evaluations with jitter
4. Manages rule lifecycle (create, update, delete)

**Scheduler Structure** (lines 60-110):
```go
type schedule struct {
    baseInterval time.Duration           // Fastest possible check interval
    registry     ruleRegistry            // Active rule routines
    retryConfig  RetryConfig             // Exponential backoff configuration
    clock        clock.Clock
    jitterEvaluations JitterStrategy     // Load distribution strategy
    // ... other fields
}
```

**Main Loop** (lines 246-267):
```go
func (sch *schedule) schedulePeriodic(ctx context.Context, t *ticker.T) error {
    dispatcherGroup, ctx := errgroup.WithContext(ctx)
    for {
        select {
        case tick := <-t.C:
            sch.processTick(ctx, dispatcherGroup, tick)
        case <-ctx.Done():
            return dispatcherGroup.Wait()
        }
    }
}
```

#### Jitter Strategy

**File**: `/Users/csai/workspace/experiments/test-codebases/grafana-test/pkg/services/ngalert/schedule/jitter.go`

Three jitter strategies distribute evaluation load:

```go
const (
    JitterNever    JitterStrategy = iota  // No jitter
    JitterByGroup                          // Same offset for rules in same group
    JitterByRule                           // Individual offset per rule
)
```

**Offset Calculation** (lines 45-63):
```go
func jitterOffsetInTicks(r *ngmodels.AlertRule, baseInterval time.Duration, strategy JitterStrategy) int64 {
    itemFrequency := r.IntervalSeconds / int64(baseInterval.Seconds())
    offset := jitterHash(r, strategy) % uint64(itemFrequency)
    return int64(offset)
}
```

#### Retry Logic

**File**: `/Users/csai/workspace/experiments/test-codebases/grafana-test/pkg/services/ngalert/schedule/retry.go`

Exponential backoff retry for failed evaluations:

```go
func newExponentialBackoffRetryer(
    maxRetries int64,
    initialRetryDelay time.Duration,
    maxRetryDelay time.Duration,
    randomizationFactor float64,
    clock clock.Clock,
) *exponentialBackoffRetryer
```

**Configuration** (from schedule.go lines 328-334):
```go
RetryConfig: schedule.RetryConfig{
    MaxAttempts:         ng.Cfg.UnifiedAlerting.MaxAttempts,
    InitialRetryDelay:   ng.Cfg.UnifiedAlerting.InitialRetryDelay,
    MaxRetryDelay:       ng.Cfg.UnifiedAlerting.MaxRetryDelay,
    RandomizationFactor: ng.Cfg.UnifiedAlerting.RandomizationFactor,
}
```

---

### 3. Evaluation Package (eval)

**File**: `/Users/csai/workspace/experiments/test-codebases/grafana-test/pkg/services/ngalert/eval/eval.go`

The eval package executes queries against datasources through the SSE pipeline:

#### Evaluator Factory

**Lines 112-123**:
```go
func NewEvaluatorFactory(
    cfg setting.UnifiedAlertingSettings,
    datasourceCache datasources.CacheService,
    expressionService *expr.Service,
) EvaluatorFactory {
    return &evaluatorImpl{
        evaluationTimeout:     cfg.EvaluationTimeout,
        evaluationResultLimit: cfg.EvaluationResultLimit,
        dataSourceCache:       datasourceCache,
        expressionService:     expressionService,
    }
}
```

#### Condition Evaluator

**Lines 51-57**:
```go
type conditionEvaluator struct {
    pipeline          expr.DataPipeline
    expressionService expressionExecutor
    condition         models.Condition
    evalTimeout       time.Duration
    evalResultLimit   int
}
```

#### Evaluation States

**Lines 277-303**:
```go
const (
    Normal     State = iota  // Condition evaluated to false
    Alerting                  // Condition evaluated to true
    Pending                   // Alerting but For duration not met
    NoData                    // Query returned no data
    Error                     // Evaluation error
    Recovering               // Normal but KeepFiringFor not met
)
```

#### Pipeline Execution

**Lines 59-94**:
```go
func (r *conditionEvaluator) EvaluateRaw(ctx context.Context, now time.Time) (resp *backend.QueryDataResponse, err error) {
    execCtx := ctx
    if r.evalTimeout >= 0 {
        timeoutCtx, cancel := context.WithTimeout(ctx, r.evalTimeout)
        defer cancel()
        execCtx = timeoutCtx
    }
    result, err := r.expressionService.ExecutePipeline(execCtx, now, r.pipeline)
    // Result limit checking...
    return result, err
}
```

---

### 4. State Manager

**File**: `/Users/csai/workspace/experiments/test-codebases/grafana-test/pkg/services/ngalert/state/manager.go`

The State Manager tracks alert instance states and manages transitions:

#### Manager Structure

**Lines 43-61**:
```go
type Manager struct {
    log     log.Logger
    metrics *metrics.State
    tracer  tracing.Tracer
    clock   clock.Clock
    cache   *cache
    ResendDelay       time.Duration
    ResolvedRetention time.Duration
    instanceStore     InstanceStore
    images            ImageCapturer
    historian         Historian
    externalURL       *url.URL
    persister         StatePersister
}
```

#### State Processing

**Lines 318-391** - `ProcessEvalResults`:
```go
func (st *Manager) ProcessEvalResults(
    ctx context.Context,
    evaluatedAt time.Time,
    alertRule *ngmodels.AlertRule,
    results eval.Results,
    extraLabels data.Labels,
    send Sender,
) StateTransitions {
    // Process results and update states
    states := st.setNextStateForRule(ctx, alertRule, results, extraLabels, logger, fn, evaluatedAt)

    // Handle stale/missing series
    missingSeriesStates, staleCount := st.processMissingSeriesStates(...)

    // Persist state changes
    st.persister.Sync(ctx, span, alertRule.GetKeyWithGroup(), allChanges)

    // Record history
    if st.historian != nil {
        st.historian.Record(ctx, history_model.NewRuleMeta(alertRule, logger), allChanges)
    }

    // Send notifications
    if send != nil {
        send(ctx, statesToSend)
    }
}
```

#### State Cache Warming

**Lines 123-229** - `Warm`:
```go
func (st *Manager) Warm(ctx context.Context, orgReader OrgReader, rulesReader RuleReader, instanceReader InstanceReader) {
    // Load existing states from database on startup
    for _, orgId := range orgIds {
        alertRules, _ := rulesReader.ListAlertRules(ctx, &ruleCmd)
        alertInstances, _ := instanceReader.ListAlertInstances(ctx, &cmd)

        for _, entry := range alertInstances {
            state := &State{
                AlertRuleUID: entry.RuleUID,
                State:        translateInstanceState(entry.CurrentState),
                // ... other fields
            }
            st.cache.set(state)
        }
    }
}
```

---

### 5. Historian Backends

**Directory**: `/Users/csai/workspace/experiments/test-codebases/grafana-test/pkg/services/ngalert/state/historian/`

#### Backend Types

Three primary backends:
1. **Annotations** - Grafana's built-in annotation system
2. **Loki** - Remote Loki instance for log-based history
3. **Prometheus** - Remote write to Prometheus/Mimir

#### Loki Backend

**File**: `/Users/csai/workspace/experiments/test-codebases/grafana-test/pkg/services/ngalert/state/historian/loki.go`

**Lines 142-162**:
```go
type RemoteLokiBackend struct {
    client         remoteLokiClient
    externalLabels map[string]string
    clock          clock.Clock
    metrics        *metrics.Historian
    log            log.Logger
    ac             AccessControl
    ruleStore      RuleStore
}

func (h *RemoteLokiBackend) Record(ctx context.Context, rule history_model.RuleMeta, states []state.StateTransition) <-chan error {
    logStream := StatesToStream(rule, states, h.externalLabels, logger)
    // Async write to Loki
    go func(ctx context.Context) {
        h.client.Push(ctx, []lokiclient.Stream{stream})
    }(writeCtx)
}
```

#### Annotation Backend

**File**: `/Users/csai/workspace/experiments/test-codebases/grafana-test/pkg/services/ngalert/state/historian/annotation.go`

**Lines 35-42**:
```go
type AnnotationBackend struct {
    store   AnnotationStore
    rules   RuleStore
    clock   clock.Clock
    metrics *metrics.Historian
    log     log.Logger
    ac      AccessControl
}
```

#### Multiple Backend Support

**File**: `/Users/csai/workspace/experiments/test-codebases/grafana-test/pkg/services/ngalert/state/historian/multiple.go`

Supports writing to multiple backends simultaneously with a primary and secondaries pattern.

---

### 6. Alertmanager Integration

**File**: `/Users/csai/workspace/experiments/test-codebases/grafana-test/pkg/services/ngalert/notifier/multiorg_alertmanager.go`

#### Multi-Organization Alertmanager

**Lines 92-118**:
```go
type MultiOrgAlertmanager struct {
    Crypto    Crypto
    ProvStore provisioningStore
    alertmanagersMtx sync.RWMutex
    alertmanagers    map[int64]Alertmanager  // Per-org AM instances
    peer             alertingNotify.ClusterPeer
    // ... configuration fields
}
```

#### Per-Org Alertmanager Sync

**Lines 301-373** - `SyncAlertmanagersForOrgs`:
```go
func (moa *MultiOrgAlertmanager) SyncAlertmanagersForOrgs(ctx context.Context, orgIDs []int64) {
    for _, orgID := range orgIDs {
        alertmanager, found := moa.alertmanagers[orgID]
        if !found {
            am, err := moa.factory(ctx, orgID)
            moa.alertmanagers[orgID] = am
        }
        // Apply configuration
        err := alertmanager.ApplyConfig(ctx, dbConfig)
    }
}
```

#### AlertsRouter

**File**: `/Users/csai/workspace/experiments/test-codebases/grafana-test/pkg/services/ngalert/sender/router.go`

Routes alerts to internal and/or external Alertmanagers:

**Lines 34-54**:
```go
type AlertsRouter struct {
    logger           log.Logger
    adminConfigStore store.AdminConfigurationStore
    sendAlertsTo     map[int64]models.AlertmanagersChoice
    externalAlertmanagers map[int64]*ExternalAlertmanager
    multiOrgNotifier *notifier.MultiOrgAlertmanager
    // ... other fields
}
```

**Lines 350-392** - `Send`:
```go
func (d *AlertsRouter) Send(ctx context.Context, key models.AlertRuleKey, alerts definitions.PostableAlerts) {
    // Send to internal Alertmanager
    if d.sendAlertsTo[key.OrgID] != models.ExternalAlertmanagers {
        n, _ := d.multiOrgNotifier.AlertmanagerFor(key.OrgID)
        n.PutAlerts(ctx, alerts)
    }

    // Send to external Alertmanager(s)
    if s, ok := d.externalAlertmanagers[key.OrgID]; ok {
        s.SendAlerts(alerts)
    }
}
```

---

### 7. Recording Rules Implementation

**File**: `/Users/csai/workspace/experiments/test-codebases/grafana-test/pkg/services/ngalert/schedule/recording_rule.go`

Recording rules write query results as metrics:

**Lines 32-57**:
```go
type recordingRule struct {
    key         ngmodels.AlertRuleKeyWithGroup
    ctx         context.Context
    evalCh      chan *Evaluation
    retryConfig RetryConfig
    clock       clock.Clock
    evalFactory eval.EvaluatorFactory
    cfg         setting.RecordingRuleSettings
    writer      RecordingWriter
    // ... status tracking fields
}
```

**Evaluation and Write** (lines 269-317):
```go
func (r *recordingRule) tryEvaluation(ctx context.Context, ev *Evaluation, logger log.Logger) error {
    // Execute query pipeline
    result, err := r.buildAndExecutePipeline(ctx, evalCtx, ev, logger)

    // Get frames from result
    frames, err := r.frameRef(ev.rule.Record.From, result)

    // Write to remote write endpoint
    err = r.writer.WriteDatasource(ctx, ev.rule.Record.TargetDatasourceUID,
        ev.rule.Record.Metric, ev.scheduledAt, frames, ev.rule.OrgID, filteredLabels)
}
```

---

### 8. Multi-Instance HA with Redis

**File**: `/Users/csai/workspace/experiments/test-codebases/grafana-test/pkg/services/ngalert/notifier/redis_peer.go`

#### Redis Peer Implementation

**Lines 63-91**:
```go
type redisPeer struct {
    name      string
    redis     redis.UniversalClient
    prefix    string
    states    map[string]alertingCluster.State
    subs      map[string]*redis.PubSub
    readyc    chan struct{}
    shutdownc chan struct{}
    pushPullInterval time.Duration
    members   []string
    // ... metrics fields
}
```

#### Clustering Setup

**Lines 182-250** in `multiorg_alertmanager.go`:
```go
func (moa *MultiOrgAlertmanager) setupClustering(cfg *setting.Cfg) error {
    // Redis setup
    if cfg.UnifiedAlerting.HARedisAddr != "" {
        redisPeer, err := newRedisPeer(redisConfig{
            addr:         cfg.UnifiedAlerting.HARedisAddr,
            name:         cfg.UnifiedAlerting.HARedisPeerName,
            prefix:       cfg.UnifiedAlerting.HARedisPrefix,
            // ... other config
        }, clusterLogger, moa.metrics.Registerer, cfg.UnifiedAlerting.HAPushPullInterval)
        moa.peer = redisPeer
        return nil
    }

    // Memberlist (gossip) setup
    if len(cfg.UnifiedAlerting.HAPeers) > 0 {
        peer, _ := alertingCluster.Create(...)
        peer.Join(...)
        moa.peer = peer
    }
}
```

#### State Synchronization

**Lines 462-509** - State merge via pub/sub:
```go
func (p *redisPeer) AddState(key string, state alertingCluster.State, _ prometheus.Registerer) alertingCluster.ClusterChannel {
    p.states[key] = state
    sub := p.redis.Subscribe(context.Background(), p.withPrefix(key))
    go p.receiveLoop(sub)
    return newRedisChannel(p, key, p.withPrefix(key), update)
}

func (p *redisPeer) mergePartialState(buf []byte) {
    var part alertingClusterPB.Part
    proto.Unmarshal(buf, &part)
    s, ok := p.states[part.Key]
    s.Merge(part.Data)
}
```

#### Heartbeat and Member Discovery

**Lines 249-326**:
```go
func (p *redisPeer) heartbeatLoop() {
    ticker := time.NewTicker(heartbeatInterval)  // 5 seconds
    for {
        p.redis.Set(context.Background(), p.withPrefix(p.name), time.Now().Unix(), time.Minute*5)
    }
}

func (p *redisPeer) membersSync() {
    members, _ := p.membersScan()  // SCAN for peer-* keys
    peers := p.filterUnhealthyMembers(members, values)  // Filter by heartbeat timeout
    p.members = peers
}
```

---

## Architecture Diagrams

### Overall System Architecture

```mermaid
graph TB
    subgraph "Rule Management"
        API[REST API] --> Store[(Database)]
        Prov[Provisioning] --> Store
    end

    subgraph "Evaluation Engine"
        Sched[Scheduler] --> Registry[Rule Registry]
        Registry --> AR[Alert Rules]
        Registry --> RR[Recording Rules]
        AR --> Eval[Evaluator]
        RR --> Eval
        Eval --> SSE[SSE Pipeline]
        SSE --> DS[Datasources]
    end

    subgraph "State Management"
        AR --> SM[State Manager]
        SM --> Cache[State Cache]
        SM --> Persist[State Persister]
        Persist --> Store
        SM --> Hist[Historian]
        Hist --> Loki[(Loki)]
        Hist --> Ann[(Annotations)]
        Hist --> Prom[(Prometheus)]
    end

    subgraph "Notification System"
        SM --> Router[Alerts Router]
        Router --> MOA[MultiOrg Alertmanager]
        Router --> ExtAM[External Alertmanagers]
        MOA --> AM1[Org 1 AM]
        MOA --> AM2[Org 2 AM]
        AM1 --> Notif[Notifications]
        AM2 --> Notif
    end

    subgraph "High Availability"
        AM1 --> Peer[Cluster Peer]
        AM2 --> Peer
        Peer --> Redis[(Redis)]
        Peer --> Gossip[Memberlist]
    end

    Store --> Sched
```

### Alert Rule Evaluation Flow

```mermaid
sequenceDiagram
    participant T as Ticker
    participant S as Scheduler
    participant R as Rule Registry
    participant E as Evaluator
    participant DS as Datasource
    participant SM as State Manager
    participant H as Historian
    participant AM as Alertmanager

    T->>S: Tick Event
    S->>S: Calculate Jitter Offsets
    S->>R: Get Ready Rules

    loop For Each Ready Rule
        S->>E: Create Evaluator
        E->>DS: Execute Queries
        DS-->>E: Query Results
        E->>E: Evaluate Condition
        E-->>S: Eval Results

        S->>SM: Process Results
        SM->>SM: Update State Cache
        SM->>H: Record Transitions
        SM->>AM: Send Alerts
    end

    Note over S,E: Retry with Exponential Backoff on Failure
```

### State Transition Diagram

```mermaid
stateDiagram-v2
    [*] --> Normal: Initial
    Normal --> Pending: Condition True
    Normal --> NoData: No Data
    Normal --> Error: Eval Error

    Pending --> Alerting: For Duration Met
    Pending --> Normal: Condition False
    Pending --> NoData: No Data
    Pending --> Error: Eval Error

    Alerting --> Recovering: Condition False
    Alerting --> NoData: No Data
    Alerting --> Error: Eval Error

    Recovering --> Normal: KeepFiringFor Met
    Recovering --> Alerting: Condition True

    NoData --> Normal: Condition False
    NoData --> Alerting: Condition True
    NoData --> Pending: Condition True (For not met)

    Error --> Normal: Condition False
    Error --> Alerting: Condition True
    Error --> Pending: Condition True (For not met)
```

### High Availability Architecture

```mermaid
graph TB
    subgraph "Grafana Instance 1"
        S1[Scheduler] --> AM1[Alertmanager]
        AM1 --> P1[Redis Peer]
    end

    subgraph "Grafana Instance 2"
        S2[Scheduler] --> AM2[Alertmanager]
        AM2 --> P2[Redis Peer]
    end

    subgraph "Grafana Instance 3"
        S3[Scheduler] --> AM3[Alertmanager]
        AM3 --> P3[Redis Peer]
    end

    subgraph "Redis Cluster"
        R[(Redis)]
        R --> Sub1[State Channel]
        R --> Sub2[Full State Channel]
        R --> HB[Heartbeat Keys]
    end

    P1 <--> R
    P2 <--> R
    P3 <--> R

    Note1[Each instance:<br/>- Evaluates its assigned rules<br/>- Syncs silences/nflog via Redis<br/>- Position-based deduplication]
```

---

## Code References Summary

| Component | File | Key Lines |
|-----------|------|-----------|
| Main Service | `pkg/services/ngalert/ngalert.go` | 63-488 |
| Scheduler | `pkg/services/ngalert/schedule/schedule.go` | 60-452 |
| Alert Rule Routine | `pkg/services/ngalert/schedule/alert_rule.go` | 113-564 |
| Recording Rule | `pkg/services/ngalert/schedule/recording_rule.go` | 32-367 |
| Jitter Strategy | `pkg/services/ngalert/schedule/jitter.go` | 1-81 |
| Retry Logic | `pkg/services/ngalert/schedule/retry.go` | 1-37 |
| Evaluator | `pkg/services/ngalert/eval/eval.go` | 29-891 |
| State Manager | `pkg/services/ngalert/state/manager.go` | 43-655 |
| Loki Historian | `pkg/services/ngalert/state/historian/loki.go` | 142-658 |
| Annotation Historian | `pkg/services/ngalert/state/historian/annotation.go` | 35-275 |
| MultiOrg Alertmanager | `pkg/services/ngalert/notifier/multiorg_alertmanager.go` | 92-603 |
| Alertmanager | `pkg/services/ngalert/notifier/alertmanager.go` | 51-504 |
| Alerts Router | `pkg/services/ngalert/sender/router.go` | 34-441 |
| Redis Peer (HA) | `pkg/services/ngalert/notifier/redis_peer.go` | 63-657 |
| Rule Storage | `pkg/services/ngalert/store/alert_rule.go` | Full file |
| Provisioning | `pkg/services/ngalert/provisioning/alert_rules.go` | Full file |
| Alert Rule Model | `pkg/services/ngalert/models/alert_rule.go` | Full file |

---

## Configuration Options

Key configuration settings from `setting.UnifiedAlertingSettings`:

| Setting | Description |
|---------|-------------|
| `BaseInterval` | Minimum evaluation interval (scheduler tick rate) |
| `MinInterval` | Minimum allowed rule interval |
| `MaxAttempts` | Maximum evaluation retry attempts |
| `InitialRetryDelay` | Starting delay for exponential backoff |
| `MaxRetryDelay` | Maximum delay between retries |
| `RandomizationFactor` | Jitter factor for retry delays |
| `EvaluationTimeout` | Maximum time for single evaluation |
| `DisableJitter` | Disable evaluation jitter |
| `HAPeers` | Memberlist peer addresses |
| `HARedisAddr` | Redis address for HA |
| `HAPushPullInterval` | Full state sync interval |
| `StateHistory.Backend` | Historian backend type |

---

This document provides a comprehensive overview of Grafana's Unified Alerting system architecture, covering all major components from rule storage through evaluation, state management, and notification delivery, including high availability mechanisms.
