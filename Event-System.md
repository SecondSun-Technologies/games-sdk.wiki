# 📡 Event System

The event system is how games communicate observations to the platform. Events are the **only** way games send information outward.

---

## 🎯 The Event Contract

```typescript
// emit() guarantees:
// ✅ Returns void (never a Promise)
// ✅ Never throws
// ✅ Never blocks
// ✅ Never confirms delivery

emit(event);  // Fire and forget. Move on.
```

> [!IMPORTANT]
> **Fire and forget.** Don't await, don't check return values, don't wrap in try/catch. The SDK handles everything.

---

## 📊 Event Categories

```mermaid
mindmap
  root((Events))
    Session
      SESSION_STARTED
      SESSION_ENDED
      SESSION_ABORTED
    Progression
      LEVEL_STARTED
      LEVEL_COMPLETED
      LEVEL_FAILED
      CHECKPOINT_REACHED
    Performance
      PERFORMANCE_REPORTED
    Time
      ACTIVE_TIME_REPORTED
    Friction
      FRICTION_REPORTED
    Errors
      ERROR_MADE
      FAILURE_OCCURRED
    State
      SAVE_GAME_STATE
    User
      USER_SIGNAL
    Dev
      DEV_LOG
```

---

## 🔄 Session Lifecycle Events

Platform-acknowledged events for session tracking.

### SESSION_STARTED

Acknowledge that a session has begun.

```typescript
emit({
  type: 'SESSION_STARTED',
  sessionId: context.sessionId,
});
```

### SESSION_ENDED

Report normal session completion.

```typescript
emit({
  type: 'SESSION_ENDED',
  sessionId: context.sessionId,
  reason: 'completed',  // 'completed' | 'user_exit' | 'timeout'
  totalDurationMs: createDuration(300000),
});
```

| Reason | When to Use |
|--------|-------------|
| `completed` | User finished all intended activities |
| `user_exit` | User chose to leave early |
| `timeout` | Session time limit reached |

### SESSION_ABORTED

Report abnormal session termination.

```typescript
emit({
  type: 'SESSION_ABORTED',
  sessionId: context.sessionId,
  reason: 'crash',  // 'crash' | 'force_close' | 'platform_termination' | 'network_error'
  durationBeforeAbortMs: createDuration(45000),
});
```

> [!WARNING]
> `SESSION_ABORTED` should only be used for unexpected terminations, not normal exits.

---

## 📈 Progression Events

Track where the user is in the game.

### LEVEL_STARTED

```typescript
emit({
  type: 'LEVEL_STARTED',
  levelId: createLevelId('level-1'),
  attemptNumber: 1,
  difficulty: createDifficulty(5),
});
```

### LEVEL_COMPLETED

```typescript
emit({
  type: 'LEVEL_COMPLETED',
  levelId: createLevelId('level-1'),
  attemptNumber: 1,
  durationMs: createDuration(45000),
  difficulty: createDifficulty(5),
});
```

### LEVEL_FAILED

```typescript
emit({
  type: 'LEVEL_FAILED',
  levelId: createLevelId('level-1'),
  attemptNumber: 2,
  durationMs: createDuration(30000),
  difficulty: createDifficulty(5),
  failureReason: 'timeout',  // Optional
});
```

### CHECKPOINT_REACHED

```typescript
emit({
  type: 'CHECKPOINT_REACHED',
  levelId: createLevelId('level-1'),
  checkpointId: 'checkpoint-3',
  elapsedMs: createDuration(15000),
});
```

---

## 🎯 Performance Events

Multi-dimensional performance metrics.

> [!IMPORTANT]
> **Never emit a single "score."** Emit the raw facts; let the platform calculate scores.

### PERFORMANCE_REPORTED

```typescript
emit({
  type: 'PERFORMANCE_REPORTED',
  accuracy: 0.92,           // 0-1, proportion correct
  reactionTimeMs: 380,      // Response time in ms
  errorCount: 3,            // Count of mistakes
  hintsUsed: 1,             // Assists used
  streakLength: 5,          // Best consecutive successes
  successRate: 0.88,        // 0-1
  itemsCompleted: 10,       // Items finished
  levelId: createLevelId('level-1'),  // Optional context
});
```

> [!TIP]
> All fields are optional. Emit only what's relevant to your game.

| Field | Type | Meaning |
|-------|------|---------|
| `accuracy` | 0-1 | Proportion of correct responses |
| `reactionTimeMs` | number | Average response time |
| `errorCount` | integer | Total mistakes made |
| `hintsUsed` | integer | Help requests |
| `streakLength` | integer | Best consecutive correct |
| `successRate` | 0-1 | Success ratio |
| `itemsCompleted` | integer | Number of items done |

---

## ⏱️ Time Events

### ACTIVE_TIME_REPORTED

```typescript
emit({
  type: 'ACTIVE_TIME_REPORTED',
  activeDurationMs: createDuration(280000),
  idleDurationMs: createDuration(20000),  // Optional
  pausesCount: 2,                          // Optional
  levelId: createLevelId('level-1'),       // Optional
});
```

---

## 🎚️ Friction Events

Games claim difficulty; the platform verifies against outcomes.

### FRICTION_REPORTED

```typescript
emit({
  type: 'FRICTION_REPORTED',
  claimedDifficulty: createDifficulty(7),
  cognitiveLoadType: 'memory',  // 'memory' | 'focus' | 'speed' | 'regulation' | 'planning' | 'mixed'
  ruleChangesCount: 2,           // Optional
  simultaneousElementsCount: 4,  // Optional
  levelId: createLevelId('level-1'),  // Optional
});
```

| Cognitive Load Type | Description |
|---------------------|-------------|
| `memory` | Recall and retention |
| `focus` | Sustained attention |
| `speed` | Quick processing |
| `regulation` | Emotional control |
| `planning` | Executive function |
| `mixed` | Multiple domains |

---

## ❌ Error Events

> [!NOTE]
> Failure is informative. **Never shame users.** Errors are data points, not judgments.

### ERROR_MADE

Individual mistakes during play.

```typescript
emit({
  type: 'ERROR_MADE',
  errorType: 'wrong_input',  // 'wrong_input' | 'timeout' | 'rule_violation' | etc.
  count: 1,                   // Optional
  levelId: createLevelId('level-1'),  // Optional
  context: { expected: 'A', got: 'B' },  // Optional debug data
});
```

### FAILURE_OCCURRED

Level termination due to failure.

```typescript
emit({
  type: 'FAILURE_OCCURRED',
  failureType: 'error_threshold',  // 'error_threshold' | 'time_expired' | 'resource_depleted' | 'invalid_state'
  errorCount: 5,     // Optional
  levelId: createLevelId('level-1'),  // Optional
});
```

> [!TIP]
> You might emit many `ERROR_MADE` events before one `FAILURE_OCCURRED`. They track different granularities.

---

## 💾 State Persistence Events

### SAVE_GAME_STATE

```typescript
emit({
  type: 'SAVE_GAME_STATE',
  stateBlob: {
    highScore: 1000,
    unlockedLevels: [1, 2, 3],
    settings: { difficulty: 'hard' },
  },
  schemaVersion: 1,
});
```

| Constraint | Limit |
|------------|-------|
| Max size | ~1MB |
| Format | JSON-serializable |
| Owner | Game owns schema and migration |

> [!WARNING]
> Large save events may be dropped. Keep state minimal.

---

## 👤 User Signal Events

Voluntary self-reports from users.

### USER_SIGNAL

```typescript
emit({
  type: 'USER_SIGNAL',
  signalType: 'felt_hard',  // See table below
  value: 0.8,                // Optional, 0-1 intensity
  levelId: createLevelId('level-1'),  // Optional
});
```

| Signal Type | Meaning |
|-------------|---------|
| `felt_easy` | User felt it was too simple |
| `felt_hard` | User felt challenged |
| `felt_stressed` | User felt anxious |
| `felt_calm` | User felt relaxed |
| `wants_more` | User wants to continue |
| `wants_stop` | User wants to stop |
| `enjoying` | User is having fun |
| `frustrated` | User is frustrated |

---

## 🛠️ Development Events

### DEV_LOG

```typescript
emit({
  type: 'DEV_LOG',
  message: 'Debug info here',
  data: { foo: 'bar' },  // Optional
  level: 'debug',        // 'debug' | 'info' | 'warn' | 'error'
});
```

> [!CAUTION]
> `DEV_LOG` events are **completely stripped in production**. Use them freely during development.

---

## ✅ Validation Behavior

### Clamping Policy

| Field Type | Behavior |
|------------|----------|
| `accuracy`, `successRate`, `value` | Clamp to [0, 1] |
| `reactionTimeMs`, counts | Clamp to ≥ 0 |
| IDs, enums, types | Reject if invalid |

### Dev vs Production

| Mode | Invalid Event | Out-of-Range Value |
|------|---------------|-------------------|
| **Development** | 🔴 console.error + drop | 🟡 console.warn + clamp |
| **Production** | Silent drop | Silent clamp |

---

## 📊 Event Budget Guidelines

| Events per Session | Assessment |
|--------------------|------------|
| **10–50** | ✅ Healthy |
| **100+** | ⚠️ Too chatty — reconsider granularity |
| **1–2** | ⚠️ Not enough signal — add more observations |

> [!TIP]
> Emit at **logical boundaries** (level start, level end, checkpoints) rather than every frame or click.

---

## ⏭️ Next Steps

| Topic | Description |
|-------|-------------|
| [[State Management]] | Persistent state and SAVE_GAME_STATE |
| [[Developer Tooling]] | Event inspector for debugging |
| [[API Reference]] | Complete event type reference |
