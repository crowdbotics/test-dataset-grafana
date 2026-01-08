# Question 7: Alert Lifecycle in Grafana's Unified Alerting System

## Executive Summary

Grafana's unified alerting system implements a sophisticated pipeline that takes alert rules from evaluation through notification delivery. The system is built on a distributed architecture with clear separation of concerns across four major components:

**1. Scheduler (`/pkg/services/ngalert/schedule/`)** - The heartbeat of the system that orchestrates rule evaluation at configured intervals. The scheduler maintains a registry of active rules, manages evaluation timing with jitter support, and handles rule lifecycle (creation, updates, deletion). It fetches rules from the database periodically, schedules them based on their intervals, and dispatches evaluations to individual rule routines.

**2. State Manager (`/pkg/services/ngalert/state/`)** - The memory and intelligence layer that tracks every alert instance's lifecycle. It maintains an in-memory cache organized by `orgID → ruleUID → stateID`, computing state transitions based on evaluation results and alert rule configuration (for duration, keep-firing-for, error/no-data handling). The state manager determines when alerts should fire, resolve, or enter intermediate states like Pending or Recovering.

**3. Alertmanager Integration (`/pkg/services/ngalert/notifier/`)** - The notification routing and delivery system. It converts state transitions to Prometheus-compatible PostableAlerts, manages a multi-org architecture where each organization has its own Alertmanager instance, handles notification routing based on label matchers, manages silences and notification logs, and supports clustering for high availability.

**4. Frontend Components (`/public/app/features/alerting/unified/`)** - The user interface that displays alert state in real-time. Built with React, TypeScript, and RTK Query, it polls the backend API every 2 minutes, renders alert rules with their current states, displays alert instances with labels and annotations, and provides interactive controls for managing rules and silences.

The complete lifecycle follows this flow: The scheduler ticks → Rule evaluation triggers → Query execution → Results returned → State manager processes results → State transitions computed → PostableAlerts created → Sent to Alertmanager → Notifications dispatched → Frontend polls API → UI updates with new state.

Key architectural decisions include: in-memory state cache for fast access with async database persistence, exponential backoff retry logic for transient failures, state transitions tracked with previous state for proper notification resolution, and jitter applied to spread evaluation load evenly across the interval.

Performance optimizations include: parallel evaluation of multiple rules within a tick, non-blocking channels for rule communication, periodic database persistence to reduce write load, and fingerprint-based state identification for efficient lookups.

The system handles edge cases gracefully: missing series detection with configurable resolution delays, stale state cleanup for disappeared time series, paused rules with state preservation, and error/no-data states with special handling via DatasourceError and DatasourceNoData alerts.

## Detailed Answer

### 1. Rule Scheduling Architecture

#### 1.1 Scheduler Core (`schedule.go`)

The scheduler is the orchestrator of the entire alerting pipeline. At its core is a ticker-based event loop that runs continuously until the context is canceled.

**Key Components:**

```go
// Location: /pkg/services/ngalert/schedule/schedule.go:60-110
type schedule struct {
    baseInterval time.Duration              // Base tick rate (e.g., 10s)
    registry ruleRegistry                   // Active rule routines
    clock clock.Clock                       // For testing and time management
    evaluatorFactory eval.EvaluatorFactory  // Creates rule evaluators
    ruleStore RulesStore                    // Database access for rules
    stateManager *state.Manager             // State tracking
    alertsSender AlertsSender               // Sends to Alertmanager
    schedulableAlertRules alertRulesRegistry // Current rules to consider
}
```

**The Main Event Loop:**

```go
// Location: /pkg/services/ngalert/schedule/schedule.go:246-267
func (sch *schedule) schedulePeriodic(ctx context.Context, t *ticker.T) error {
    dispatcherGroup, ctx := errgroup.WithContext(ctx)
    for {
        select {
        case tick := <-t.C:
            start := time.Now().Round(0)
            sch.metrics.BehindSeconds.Set(start.Sub(tick).Seconds())
            sch.processTick(ctx, dispatcherGroup, tick)
            sch.metrics.SchedulePeriodicDuration.Observe(time.Since(start).Seconds())
        case <-ctx.Done():
            waitErr := dispatcherGroup.Wait()
            return waitErr
        }
    }
}
```

#### 1.2 Tick Processing

Each tick involves several critical steps:

**Step 1: Fetch Updated Rules**

```go
// Location: /pkg/services/ngalert/schedule/fetcher.go:14-41
func (sch *schedule) updateSchedulableAlertRules(ctx context.Context) (diff, error) {
    // Check if rules need updating by comparing keys
    keys, err := sch.ruleStore.GetAlertRulesKeysForScheduling(ctx)
    if !sch.schedulableAlertRules.needsUpdate(keys) {
        return diff{}, nil  // No changes, skip refetch
    }

    // Fetch full rule definitions
    q := models.GetAlertRulesForSchedulingQuery{
        PopulateFolders: !sch.disableGrafanaFolder,
    }
    err := sch.ruleStore.GetAlertRulesForScheduling(ctx, &q)

    // Update registry and return diff of changed rules
    d := sch.schedulableAlertRules.set(q.ResultRules, q.ResultFoldersTitles)
    return d, nil
}
```

**Step 2: Determine Which Rules to Evaluate**

```go
// Location: /pkg/services/ngalert/schedule/schedule.go:368-379
// Calculate if rule should run on this tick
itemFrequency := item.IntervalSeconds / int64(sch.baseInterval.Seconds())
offset := jitterOffsetInTicks(item, sch.baseInterval, sch.jitterEvaluations)
isReadyToRun := item.IntervalSeconds != 0 && (tickNum%itemFrequency)-offset == 0

if isReadyToRun {
    readyToRun = append(readyToRun, readyToRunItem{
        ruleRoutine: ruleRoutine,
        Evaluation: Evaluation{
            scheduledAt: tick,
            rule:        item,
            folderTitle: folderTitle,
        }
    })
}
```

The scheduler uses modulo arithmetic to determine if a rule should fire on the current tick. For example, with a 10s base interval and a 60s rule interval, the rule fires when `tickNum % 6 == 0`.

**Step 3: Jitter Application**

```go
// Location: /pkg/services/ngalert/schedule/schedule.go:403-410
var step int64
if len(readyToRun) > 0 {
    step = sch.baseInterval.Nanoseconds() / int64(len(readyToRun))
}

for i := range sequences {
    time.AfterFunc(time.Duration(int64(i)*step), sch.runJobFn(readyToRunItem(sequences[i])))
}
```

Jitter spreads evaluations evenly across the tick interval to avoid thundering herd problems and distribute database load.

#### 1.3 Per-Rule Evaluation Routine

Each alert rule gets its own goroutine with dedicated channels:

```go
// Location: /pkg/services/ngalert/schedule/alert_rule.go:113-139
type alertRule struct {
    key                ngmodels.AlertRuleKeyWithGroup
    evalCh             chan *Evaluation      // Scheduled evaluations
    updateCh           chan *Evaluation      // Rule updates
    ctx                context.Context
    stopFn             util.CancelCauseFunc
    stateManager       *state.Manager
    sender             AlertsSender
    evalFactory        eval.EvaluatorFactory
}
```

**The Rule Evaluation Loop:**

```go
// Location: /pkg/services/ngalert/schedule/alert_rule.go:251-398
func (a *alertRule) Run() error {
    for {
        select {
        case ctx := <-a.updateCh:
            // Handle rule updates - reset state if fingerprint changed
            fp := ctx.Fingerprint()
            if a.currentFingerprint != fp {
                a.resetState(grafanaCtx, ctx.rule, ctx.rule.IsPaused)
                a.currentFingerprint = fp
            }

        case ctx := <-a.evalCh:
            // Handle scheduled evaluation
            retryer := newExponentialBackoffRetryer(...)

            for {
                if ctx.rule.IsPaused {
                    return  // Skip paused rules
                }

                // Execute evaluation with retry
                err := a.evaluate(tracingCtx, ctx, span, shouldRetry, logger)
                if err == nil {
                    return  // Success
                }

                // Wait and retry
                nextDelay := retryer.NextAttemptIn()
                <-a.clock.After(nextDelay)
            }

        case <-grafanaCtx.Done():
            // Clean up state and send resolved notifications
            if errors.Is(reason, errRuleDeleted) {
                stateTransitions := a.stateManager.DeleteStateByRuleUID(...)
                a.expireAndSend(grafanaCtx, stateTransitions)
            }
            return nil
        }
    }
}
```

### 2. Rule Evaluation Process

#### 2.1 Query Execution

```go
// Location: /pkg/services/ngalert/schedule/alert_rule.go:400-423
func (a *alertRule) evaluate(ctx context.Context, e *Evaluation, ...) error {
    // Create evaluation context with previous results
    evalCtx := eval.NewContextWithPreviousResults(ctx,
        SchedulerUserFor(e.rule.OrgID),
        a.newLoadedMetricsReader(e.rule))

    // Build evaluator from rule condition
    ruleEval, err := a.evalFactory.Create(evalCtx,
        e.rule.GetEvalCondition().WithSource("scheduler").WithFolder(e.folderTitle))

    // Execute evaluation
    results, err := ruleEval.Evaluate(ctx, e.scheduledAt)
    dur := a.clock.Now().Sub(start)
}
```

The evaluator executes the alert rule's query expressions against the configured data sources. This involves:
- Building the query pipeline from the rule's condition
- Executing each query in the pipeline
- Processing expressions (reduce, math, threshold)
- Returning results with labels for each alert instance

#### 2.2 Handling Evaluation Results

```go
// Location: /pkg/services/ngalert/schedule/alert_rule.go:432-461
if err != nil || results.HasErrors() {
    evalAttemptFailures.Inc()

    // Retry if not last attempt and errors are retryable
    if retry {
        if err != nil {
            return fmt.Errorf("server side expressions pipeline returned an error: %w", err)
        }
        if !results.HasNonRetryableErrors() {
            return fmt.Errorf("the result-set has errors that can be retried: %w", results.Error())
        }
    }

    // Create error result for state processing
    if results == nil {
        results = append(results, eval.NewResultFromError(err, e.scheduledAt, dur))
    }
}
```

Retry logic distinguishes between:
- **Transient errors** (network timeouts, temporary unavailability) - retried with exponential backoff
- **Permanent errors** (query syntax errors, missing data sources) - fail immediately

### 3. State Management

#### 3.1 State Manager Architecture

The state manager is the brain of the alerting system, making decisions about when alerts should fire and resolve:

```go
// Location: /pkg/services/ngalert/state/manager.go:43-61
type Manager struct {
    log               log.Logger
    cache             *cache                    // In-memory state
    clock             clock.Clock
    ResendDelay       time.Duration             // How often to resend
    ResolvedRetention time.Duration             // How long to retain resolved
    instanceStore     InstanceStore             // Database persistence
    images            ImageCapturer             // Screenshot capture
    historian         Historian                 // State history logging
    persister         StatePersister            // Async/sync persistence
}
```

#### 3.2 State Cache Structure

```go
// Location: /pkg/services/ngalert/state/cache.go:25-29
type cache struct {
    states    map[int64]map[string]*ruleStates  // orgID > alertRuleUID > stateID > state
    mtxStates sync.RWMutex
    metrics   alertMetrics
}
```

The cache is organized hierarchically:
1. **Organization level** - Isolates tenants
2. **Rule level** - Groups all instances of a rule
3. **Instance level** - Individual alert instances identified by label fingerprint

#### 3.3 Processing Evaluation Results

```go
// Location: /pkg/services/ngalert/state/manager.go:318-391
func (st *Manager) ProcessEvalResults(
    ctx context.Context,
    evaluatedAt time.Time,
    alertRule *ngModels.AlertRule,
    results eval.Results,
    extraLabels data.Labels,
    send Sender,
) StateTransitions {
    // Compute state transitions for each result
    states := st.setNextStateForRule(ctx, alertRule, results, extraLabels,
        logger, takeImageFn, evaluatedAt)

    // Handle missing series (stale states)
    missingSeriesStates, staleCount := st.processMissingSeriesStates(
        logger, evaluatedAt, alertRule, states, takeImageFn)

    allChanges := StateTransitions(append(states, missingSeriesStates...))

    // Determine which states need notification
    var statesToSend StateTransitions
    if send != nil {
        statesToSend = st.updateLastSentAt(allChanges, evaluatedAt)
    }

    // Persist to database
    st.persister.Sync(ctx, span, alertRule.GetKeyWithGroup(), allChanges)

    // Record in history
    if st.historian != nil {
        st.historian.Record(ctx, history_model.NewRuleMeta(alertRule, logger), allChanges)
    }

    // Send notifications
    if send != nil {
        send(ctx, statesToSend)
    }

    return allChanges
}
```

#### 3.4 State Transition Logic

The state manager implements a finite state machine for each alert instance:

```
Normal → Pending → Alerting → Recovering → Normal
   ↓        ↓         ↓           ↓          ↓
  Error    Error    Error       Error     Error
   ↓        ↓         ↓           ↓          ↓
NoData   NoData    NoData      NoData    NoData
```

**State Definitions:**

- **Normal** - Condition is not met
- **Pending** - Condition is met but "for" duration not elapsed
- **Alerting** - Condition met and "for" duration elapsed
- **Recovering** - Condition no longer met but "keep firing for" not elapsed
- **Error** - Evaluation failed
- **NoData** - No data returned from queries

**Transition Examples:**

```go
// Location: /pkg/services/ngalert/state/state.go:404-461
func resultAlerting(state *State, rule *models.AlertRule, result eval.Result, ...) {
    switch state.State {
    case eval.Alerting:
        // Already alerting - maintain state and update EndsAt
        state.Maintain(rule.IntervalSeconds, result.EvaluatedAt)

    case eval.Pending:
        // Check if "for" duration has elapsed
        if result.EvaluatedAt.Sub(state.StartsAt) >= rule.For {
            nextEndsAt := nextEndsTime(rule.IntervalSeconds, result.EvaluatedAt)
            state.SetAlerting(reason, result.EvaluatedAt, nextEndsAt)
        }

    default:
        // Transition to Pending or Alerting based on "for" setting
        nextEndsAt := nextEndsTime(rule.IntervalSeconds, result.EvaluatedAt)
        if rule.For > 0 {
            state.SetPending(reason, result.EvaluatedAt, nextEndsAt)
        } else {
            state.SetAlerting(reason, result.EvaluatedAt, nextEndsAt)
        }
    }
}
```

#### 3.5 State Persistence

The system uses a dual-mode persistence strategy:

**Async Persistence** (Default):
```go
// Location: /pkg/services/ngalert/state/persister_async.go
// Batches state updates and writes periodically
// Reduces database load for high-frequency updates
```

**Sync Persistence** (Critical Updates):
```go
// Location: /pkg/services/ngalert/state/persister_sync.go
// Immediate write for important state changes
// Used for: firing alerts, resolved alerts, rule deletion
```

### 4. Alertmanager Integration

#### 4.1 Multi-Org Architecture

```go
// Location: /pkg/services/ngalert/notifier/multiorg_alertmanager.go:92-118
type MultiOrgAlertmanager struct {
    alertmanagers    map[int64]Alertmanager  // One per org
    configStore      AlertingStore
    kvStore          kvstore.KVStore          // State persistence
    peer             alertingNotify.ClusterPeer // HA clustering
}
```

Each organization has its own Alertmanager instance with:
- Separate notification configuration
- Independent silence and notification log
- Isolated routing tree
- Own set of contact points

#### 4.2 Sending Alerts to Alertmanager

```go
// Location: /pkg/services/ngalert/schedule/alert_rule.go:497-509
func (a *alertRule) send(ctx context.Context, logger log.Logger,
    states state.StateTransitions) definitions.PostableAlerts {

    alerts := definitions.PostableAlerts{PostableAlerts: make([]models.PostableAlert, 0, len(states))}

    for _, alertState := range states {
        alerts.PostableAlerts = append(alerts.PostableAlerts,
            *state.StateToPostableAlert(alertState, a.appURL, a.featureToggles))
    }

    if len(alerts.PostableAlerts) > 0 {
        a.sender.Send(ctx, a.key.AlertRuleKey, alerts)
    }

    return alerts
}
```

#### 4.3 Converting State to PostableAlert

```go
// Location: /pkg/services/ngalert/state/compat.go:37-109
func StateToPostableAlert(transition StateTransition, appURL *url.URL,
    featureToggles featuremgmt.FeatureToggles) *models.PostableAlert {

    alertState := transition.State

    // Copy labels and annotations
    nL := alertState.Labels.Copy()
    nA := data.Labels(alertState.Annotations).Copy()

    // Add values as JSON annotation
    if len(alertState.Values) > 0 {
        if b, err := json.Marshal(alertState.Values); err == nil {
            nA[alertingModels.ValuesAnnotation] = string(b)
        }
    }

    // Add image annotations
    if alertState.Image != nil {
        attachImageAnnotations(alertState.Image, nA)
    }

    // Add state reason
    if alertState.StateReason != "" {
        nA[alertingModels.StateReasonAnnotation] = alertState.StateReason
    }

    // Generate alert URL
    var urlStr string
    if uid := nL[alertingModels.RuleUIDLabel]; len(uid) > 0 && appURL != nil {
        u := *appURL
        u.Path = path.Join(u.Path, fmt.Sprintf("/alerting/grafana/%s/view", uid))
        urlStr = u.String()
    }

    // Handle special states (NoData, Error)
    state := alertState.State
    if alertState.ResolvedAt != nil {
        state = transition.PreviousState  // Use previous state for resolution
    }

    if state == eval.NoData {
        return noDataAlert(nL, nA, alertState, urlStr)
    }

    if state == eval.Error {
        return errorAlert(nL, nA, alertState, urlStr)
    }

    return &models.PostableAlert{
        Annotations: models.LabelSet(nA),
        StartsAt:    strfmt.DateTime(alertState.StartsAt),
        EndsAt:      strfmt.DateTime(alertState.EndsAt),
        Alert: models.Alert{
            Labels:       models.LabelSet(nL),
            GeneratorURL: strfmt.URI(urlStr),
        },
    }
}
```

**Special Alert Types:**

1. **NoData Alerts** - When queries return no data:
```go
// Location: /pkg/services/ngalert/state/compat.go:115-130
func noDataAlert(labels data.Labels, annotations data.Labels,
    alertState *State, urlStr string) *models.PostableAlert {

    // Preserve original alert name in "rulename" label
    if name, ok := labels[model.AlertNameLabel]; ok {
        labels[Rulename] = name
    }

    // Replace alertname with special DatasourceNoData
    labels[model.AlertNameLabel] = NoDataAlertName

    return &models.PostableAlert{...}
}
```

2. **Error Alerts** - When evaluation fails:
```go
// Similar structure but with ErrorAlertName
```

#### 4.4 Alertmanager Routing

```go
// Location: /pkg/services/ngalert/notifier/alertmanager.go:454-467
func (am *alertmanager) PutAlerts(_ context.Context,
    postableAlerts apimodels.PostableAlerts) error {

    alerts := make(alertingNotify.PostableAlerts, 0, len(postableAlerts.PostableAlerts))
    for _, pa := range postableAlerts.PostableAlerts {
        alerts = append(alerts, &alertingNotify.PostableAlert{
            Annotations: pa.Annotations,
            EndsAt:      pa.EndsAt,
            StartsAt:    pa.StartsAt,
            Alert:       pa.Alert,
        })
    }

    return am.Base.PutAlerts(alerts)
}
```

The alerts enter the Alertmanager's routing tree where they are:
1. Matched against routing rules based on labels
2. Grouped with similar alerts
3. Deduplicated using fingerprints
4. Checked against active silences
5. Sent to configured receivers (email, Slack, PagerDuty, etc.)

### 5. Frontend Display

#### 5.1 API Integration

The frontend uses RTK Query for data fetching:

```typescript
// Location: /public/app/features/alerting/unified/api/alertRuleApi.ts:91-92
export const alertRuleApi = alertingApi.injectEndpoints({
  endpoints: (build) => ({
    // Endpoints for fetching rules and their state
  })
})
```

**Polling Configuration:**
```typescript
// Rules are polled every 2 minutes
const RULE_LIST_POLL_INTERVAL_MS = 120000;
```

#### 5.2 Alert Instance Display

```typescript
// Location: /public/app/features/alerting/unified/components/rules/AlertInstancesTable.tsx:31-99
export const AlertInstancesTable = ({ rule, instances, pagination, footerRow }: Props) => {
  const items = useMemo(
    (): AlertTableItemProps[] =>
      instances.map((instance) => ({
        data: { rule, alert: instance },
        id: alertInstanceKey(instance),
      })),
    [instances, rule]
  );

  const columns: AlertTableColumnProps[] = [
    {
      id: 'state',
      label: t('alerting.alert-instances-table.state', 'State'),
      renderCell: ({ data: { alert: { state } } }) => <AlertStateTag state={state} />,
      size: '95px',
    },
    {
      id: 'labels',
      label: t('alerting.alert-instances-table.labels', 'Labels'),
      renderCell: ({ data: { alert: { labels } } }) =>
        <AlertLabels labels={labels} labelSets={instances.map((i) => i.labels)} />,
    },
    {
      id: 'created',
      label: t('alerting.alert-instances-table.created', 'Created'),
      renderCell: ({ data: { alert: { activeAt } } }) =>
        <>{activeAt.startsWith('0001') ? '-' : dateTime(activeAt).format('YYYY-MM-DD HH:mm:ss')}</>,
      size: '150px',
    },
  ];

  return (
    <DynamicTable
      cols={columns}
      isExpandable={true}
      items={items}
      renderExpandedContent={({ data }) => <AlertInstanceDetails instance={data.alert} />}
      pagination={pagination}
    />
  );
};
```

#### 5.3 State Visualization

```typescript
// Location: /public/app/features/alerting/unified/components/rules/AlertStateTag.tsx:17-39
export const AlertStateTag = memo(({ state, isPaused = false, size = 'md', muted = false }: Props) => {
  if (isPaused) {
    return (
      <Tooltip content={t('alert-evaluation-is-currently-paused')}>
        <StateTag state="warning" size={size} muted={muted}>
          <Icon name="pause" size="xs" />
          <Trans i18nKey="alerting.alert-state-tag.paused">Paused</Trans>
        </StateTag>
      </Tooltip>
    );
  }

  return (
    <StateTag state={alertStateToState(state)} size={size} muted={muted}>
      {alertStateToReadable(state)}
    </StateTag>
  );
});
```

The frontend transforms backend state strings into user-friendly displays with appropriate colors:
- **Alerting** - Red badge
- **Pending** - Orange badge
- **Normal** - Green badge
- **NoData** - Blue badge
- **Error** - Red badge with error icon

## Code References

### Scheduler Core
- **Main Scheduler**: `/pkg/services/ngalert/schedule/schedule.go:60-184` - Scheduler struct and initialization
- **Event Loop**: `/pkg/services/ngalert/schedule/schedule.go:175-184` - Main Run method
- **Tick Processing**: `/pkg/services/ngalert/schedule/schedule.go:246-267` - schedulePeriodic loop
- **Rule Processing**: `/pkg/services/ngalert/schedule/schedule.go:276-425` - processTick implementation
- **Rule Fetching**: `/pkg/services/ngalert/schedule/fetcher.go:14-41` - updateSchedulableAlertRules

### Alert Rule Evaluation
- **Rule Routine Struct**: `/pkg/services/ngalert/schedule/alert_rule.go:113-139` - alertRule definition
- **Rule Factory**: `/pkg/services/ngalert/schedule/alert_rule.go:56-108` - newRuleFactory
- **Evaluation Loop**: `/pkg/services/ngalert/schedule/alert_rule.go:251-398` - Run method
- **Evaluate Function**: `/pkg/services/ngalert/schedule/alert_rule.go:400-495` - evaluate method with retry logic
- **Send Alerts**: `/pkg/services/ngalert/schedule/alert_rule.go:497-509` - send method
- **State Reset**: `/pkg/services/ngalert/schedule/alert_rule.go:519-526` - resetState method

### State Management
- **Manager Struct**: `/pkg/services/ngalert/state/manager.go:43-89` - Manager definition
- **Process Results**: `/pkg/services/ngalert/state/manager.go:318-391` - ProcessEvalResults
- **State Transitions**: `/pkg/services/ngalert/state/manager.go:406-469` - setNextStateForRule
- **Missing Series**: `/pkg/services/ngalert/state/manager.go:536-609` - processMissingSeriesStates
- **State Definition**: `/pkg/services/ngalert/state/state.go:27-82` - State struct
- **State Transition Struct**: `/pkg/services/ngalert/state/state.go:288-306` - StateTransition
- **Normal State**: `/pkg/services/ngalert/state/state.go:344-402` - resultNormal
- **Alerting State**: `/pkg/services/ngalert/state/state.go:404-461` - resultAlerting
- **Error State**: `/pkg/services/ngalert/state/state.go:463-516` - resultError
- **NoData State**: `/pkg/services/ngalert/state/state.go:518-561` - resultNoData
- **State Transition Logic**: `/pkg/services/ngalert/state/state.go:810-881` - transition method

### State Cache
- **Cache Struct**: `/pkg/services/ngalert/state/cache.go:25-41` - cache definition
- **Set State**: `/pkg/services/ngalert/state/cache.go:250-260` - set method
- **Get State**: `/pkg/services/ngalert/state/cache.go:262-274` - get method
- **Get All States**: `/pkg/services/ngalert/state/cache.go:276-286` - getAll method
- **Get States for Rule**: `/pkg/services/ngalert/state/cache.go:288-304` - getStatesForRuleUID
- **Remove by Rule**: `/pkg/services/ngalert/state/cache.go:307-327` - removeByRuleUID
- **Label/Annotation Expansion**: `/pkg/services/ngalert/state/cache.go:111-197` - expandAnnotationsAndLabels

### State to Alert Conversion
- **State to PostableAlert**: `/pkg/services/ngalert/state/compat.go:37-109` - StateToPostableAlert
- **NoData Alert**: `/pkg/services/ngalert/state/compat.go:115-130` - noDataAlert
- **Error Alert**: `/pkg/services/ngalert/state/compat.go:134-149` - errorAlert
- **Stopped Alerts**: `/pkg/services/ngalert/state/compat.go:152-165` - FromAlertsStateToStoppedAlert

### State Persistence
- **Interfaces**: `/pkg/services/ngalert/state/persist.go:11-62` - InstanceStore, Historian, ImageCapturer

### Alertmanager Integration
- **MultiOrg Manager**: `/pkg/services/ngalert/notifier/multiorg_alertmanager.go:92-118` - MultiOrgAlertmanager struct
- **Run Loop**: `/pkg/services/ngalert/notifier/multiorg_alertmanager.go:252-266` - Run method
- **Sync Alertmanagers**: `/pkg/services/ngalert/notifier/multiorg_alertmanager.go:301-373` - SyncAlertmanagersForOrgs
- **Get Alertmanager**: `/pkg/services/ngalert/notifier/multiorg_alertmanager.go:426-440` - AlertmanagerFor
- **Alertmanager Struct**: `/pkg/services/ngalert/notifier/alertmanager.go:51-63` - alertmanager struct
- **Create Alertmanager**: `/pkg/services/ngalert/notifier/alertmanager.go:92-177` - NewAlertmanager
- **Apply Config**: `/pkg/services/ngalert/notifier/alertmanager.go:346-408` - applyConfig
- **Put Alerts**: `/pkg/services/ngalert/notifier/alertmanager.go:454-467` - PutAlerts
- **Get Alerts**: `/pkg/services/ngalert/notifier/alerts.go:9-15` - GetAlerts, GetAlertGroups

### Frontend Components
- **Alert Instances Table**: `/public/app/features/alerting/unified/components/rules/AlertInstancesTable.tsx:31-99` - AlertInstancesTable component
- **Alert State Tag**: `/public/app/features/alerting/unified/components/rules/AlertStateTag.tsx:17-39` - AlertStateTag component
- **Alert Rule API**: `/public/app/features/alerting/unified/api/alertRuleApi.ts:91-100` - API endpoint definitions

## Architecture Diagrams

### Complete Alert Lifecycle Flow

```mermaid
sequenceDiagram
    participant S as Scheduler
    participant R as Rule Routine
    participant E as Evaluator
    participant SM as State Manager
    participant C as Cache
    participant DB as Database
    participant AM as Alertmanager
    participant N as Notifier
    participant UI as Frontend

    Note over S: Every base interval (e.g., 10s)
    S->>S: Tick received
    S->>DB: Fetch updated rules
    DB-->>S: Rules list

    S->>S: Calculate which rules to run
    S->>S: Apply jitter

    loop For each ready rule
        S->>R: Send evaluation request
        R->>E: Create evaluator
        E->>E: Execute queries
        E-->>R: Results

        alt Success
            R->>SM: ProcessEvalResults(results)
            SM->>C: Get existing state
            C-->>SM: Current state
            SM->>SM: Compute state transition

            alt State changed
                SM->>C: Update cache
                SM->>DB: Persist state (async)

                alt Needs sending
                    SM->>R: Return state transitions
                    R->>R: Convert to PostableAlerts
                    R->>AM: Send alerts
                    AM->>AM: Route by labels
                    AM->>N: Dispatch notifications
                end
            end
        else Retryable Error
            R->>R: Exponential backoff
            R->>E: Retry evaluation
        else Non-retryable Error
            R->>SM: Process error result
            SM->>SM: Transition to Error state
        end
    end

    Note over UI: Every 2 minutes
    UI->>AM: GET /api/v1/alerts
    AM-->>UI: Alert instances
    UI->>UI: Render alert table
```

### Scheduler Tick Processing Detail

```mermaid
flowchart TD
    A[Tick Received] --> B{Update Rules?}
    B -->|Yes| C[Fetch from DB]
    B -->|No| D[Use Cached Rules]
    C --> E[Calculate Diff]
    E --> F[Update Registry]

    F --> G{For Each Rule}
    G --> H{Interval Match?}
    H -->|No| G
    H -->|Yes| I{Rule Exists?}
    I -->|No| J[Create Rule Routine]
    J --> K[Start Goroutine]
    I -->|Yes| L[Get Existing]

    K --> M[Add to Ready List]
    L --> M

    M --> N{All Rules Checked?}
    N -->|No| G
    N -->|Yes| O[Calculate Jitter]
    O --> P[Schedule Evaluations]
    P --> Q[Send to Rule Channels]

    Q --> R[Check for Deleted Rules]
    R --> S{Any Deleted?}
    S -->|Yes| T[Stop Rule Routines]
    T --> U[Delete from Registry]
    U --> V[Clean State Cache]
    S -->|No| W[Done]
    V --> W
```

### State Transition State Machine

```mermaid
stateDiagram-v2
    [*] --> Normal: Initial State

    Normal --> Pending: Condition Met\n+ For > 0
    Normal --> Alerting: Condition Met\n+ For = 0
    Normal --> Error: Evaluation Error\n+ ExecErrState=Error
    Normal --> NoData: No Data\n+ NoDataState=NoData

    Pending --> Alerting: For Duration\nElapsed
    Pending --> Normal: Condition No\nLonger Met
    Pending --> Error: Evaluation Error
    Pending --> NoData: No Data

    Alerting --> Recovering: Condition No\nLonger Met +\nKeepFiringFor > 0
    Alerting --> Normal: Condition No\nLonger Met +\nKeepFiringFor = 0
    Alerting --> Error: Evaluation Error
    Alerting --> NoData: No Data
    Alerting --> Alerting: Condition Still\nMet (Maintain)

    Recovering --> Normal: KeepFiringFor\nElapsed
    Recovering --> Alerting: Condition Met\nAgain
    Recovering --> Error: Evaluation Error
    Recovering --> NoData: No Data
    Recovering --> Recovering: Waiting\n(Maintain)

    Error --> Normal: Fixed +\nExecErrState=OK
    Error --> Alerting: Fixed +\nExecErrState=Alerting
    Error --> Error: Still Erroring\n(Maintain)

    NoData --> Normal: Data Returned +\nNoDataState=OK
    NoData --> Alerting: Data Returned +\nNoDataState=Alerting
    NoData --> NoData: Still No Data\n(Maintain)

    Normal --> [*]: Rule Deleted
    Pending --> [*]: Rule Deleted
    Alerting --> [*]: Rule Deleted\n(Send Resolved)
    Recovering --> [*]: Rule Deleted\n(Send Resolved)
    Error --> [*]: Rule Deleted\n(Send Resolved)
    NoData --> [*]: Rule Deleted\n(Send Resolved)
```

### State Cache Organization

```mermaid
graph TD
    A[State Cache] --> B[Org 1]
    A --> C[Org 2]
    A --> D[Org N]

    B --> E[Rule UID abc123]
    B --> F[Rule UID def456]

    E --> G[State: labels=severity:critical]
    E --> H[State: labels=severity:warning]
    E --> I[State: labels=host:server1]

    F --> J[State: labels=region:us-east]

    G --> K[State Details:<br/>- CacheID: Fingerprint<br/>- State: Alerting<br/>- StartsAt: 2024-01-01<br/>- EndsAt: 2024-01-01<br/>- Labels: map<br/>- Annotations: map<br/>- Values: map<br/>- Image: *Image]

    style A fill:#f9f,stroke:#333,stroke-width:4px
    style B fill:#bbf,stroke:#333,stroke-width:2px
    style E fill:#bfb,stroke:#333,stroke-width:2px
    style G fill:#fbb,stroke:#333,stroke-width:2px
    style K fill:#ffffcc,stroke:#333,stroke-width:1px,text-align:left
```

### Alertmanager Multi-Org Architecture

```mermaid
graph TB
    S[Scheduler] --> MO[MultiOrgAlertmanager]

    MO --> AM1[Alertmanager Org 1]
    MO --> AM2[Alertmanager Org 2]
    MO --> AMN[Alertmanager Org N]

    AM1 --> Config1[Config Store]
    AM1 --> KV1[KV Store<br/>Silences & NfLog]
    AM1 --> RT1[Routing Tree]
    RT1 --> R1[Receivers:<br/>Email, Slack,<br/>PagerDuty, etc.]

    AM2 --> Config2[Config Store]
    AM2 --> KV2[KV Store<br/>Silences & NfLog]
    AM2 --> RT2[Routing Tree]
    RT2 --> R2[Receivers:<br/>Email, Slack,<br/>PagerDuty, etc.]

    AMN --> ConfigN[Config Store]
    AMN --> KVN[KV Store<br/>Silences & NfLog]
    AMN --> RTN[Routing Tree]
    RTN --> RN[Receivers:<br/>Email, Slack,<br/>PagerDuty, etc.]

    MO --> Cluster[HA Clustering]
    Cluster --> Peer1[Peer 1<br/>Memberlist]
    Cluster --> Peer2[Peer 2<br/>Redis]

    style MO fill:#f9f,stroke:#333,stroke-width:4px
    style AM1 fill:#bbf,stroke:#333,stroke-width:2px
    style AM2 fill:#bbf,stroke:#333,stroke-width:2px
    style AMN fill:#bbf,stroke:#333,stroke-width:2px
    style Cluster fill:#bfb,stroke:#333,stroke-width:2px
```

### Frontend Data Flow

```mermaid
sequenceDiagram
    participant U as User Browser
    participant RTK as RTK Query
    participant API as Backend API
    participant AM as Alertmanager
    participant SM as State Manager

    Note over U,RTK: Initial Page Load
    U->>RTK: Access Alert List Page
    RTK->>API: GET /api/v1/rules
    API->>SM: Get rule states
    SM-->>API: Rules with instances
    API-->>RTK: Rules JSON
    RTK->>RTK: Cache response
    RTK-->>U: Render alert table

    Note over U,RTK: Polling (every 2 min)
    loop Every 2 minutes
        RTK->>API: GET /api/v1/rules
        API->>SM: Get rule states
        SM-->>API: Updated rules
        API-->>RTK: Rules JSON

        alt Data changed
            RTK->>RTK: Update cache
            RTK-->>U: Re-render components
        else No changes
            RTK->>RTK: Use cached data
        end
    end

    Note over U,RTK: User Interaction
    U->>U: Click alert instance
    U->>RTK: Expand details
    RTK->>RTK: Render from cache
    RTK-->>U: Show annotations,<br/>labels, values

    U->>U: Click silence button
    U->>RTK: Create silence
    RTK->>API: POST /api/v2/silences
    API->>AM: Create silence
    AM-->>API: Silence ID
    API-->>RTK: Success response
    RTK->>RTK: Invalidate cache
    RTK->>API: Refetch rules
    API-->>RTK: Updated data
    RTK-->>U: Update UI
```

## Summary

Grafana's unified alerting system is a sophisticated, production-grade alerting platform that handles the complete lifecycle of alerts from evaluation to notification delivery. The architecture demonstrates several key design principles:

1. **Separation of Concerns** - Clear boundaries between scheduling, evaluation, state management, and notification
2. **Resilience** - Retry logic, state persistence, and graceful degradation
3. **Scalability** - Per-rule goroutines, jittered execution, and efficient caching
4. **Multi-tenancy** - Organization-level isolation with dedicated Alertmanagers
5. **Observability** - Comprehensive metrics, tracing, and state history

The system handles complex scenarios like missing data, evaluation errors, state transitions, and notification routing while maintaining high performance and reliability.
