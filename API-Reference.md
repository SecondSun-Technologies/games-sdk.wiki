# 📖 API Reference

Complete API documentation for the Games SDK.

---

## 📋 Table of Contents

- [Core](#core)
- [Branded Type Factories](#branded-type-factories)
- [Type Guards](#type-guards)
- [State Hooks](#state-hooks)
- [Event Types](#event-types)
- [Dev Tooling](#dev-tooling)
- [Capability APIs](#capability-apis)
- [Error Classes](#error-classes)

---

## Core

### createGame

Register a game with the platform.

```typescript
function createGame<TState = unknown>(
  config: GameConfig<TState>
): GameRegistration<TState>
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `config` | `GameConfig<TState>` | Game configuration |

**GameConfig:**

```typescript
interface GameConfig<TState> {
  metadata: GameMetadata;                              // Game metadata
  capabilities: readonly Capability[];                 // Required capabilities
  render: (props: GameRenderProps<TState>) => ReactElement;  // Render function
}
```

**Example:**

```typescript
const game = createGame({
  metadata: {
    id: 'com.example.my-game',
    name: 'My Game',
    version: '1.0.0',
    categories: ['memory'],
    recommendedSessionDurationMs: 300000,
    capabilities: ['audio'],
    stateSchemaVersion: 1,
  },
  capabilities: ['audio'],
  render: MyGameComponent,
});
```

---

### createCapabilityGuard

Create a capability guard for requesting platform features.

```typescript
function createCapabilityGuard(
  config: CapabilityGuardConfig
): CapabilityGuard
```

**CapabilityGuardConfig:**

```typescript
interface CapabilityGuardConfig {
  declaredCapabilities: readonly Capability[];
  apiFactory: CapabilityApiFactory;
  noOpApiFactory: CapabilityApiFactory;
  checkPermission?: (cap: Capability) => PermissionResult;
}
```

**Returns:**

```typescript
interface CapabilityGuard {
  getCapability<T extends Capability>(cap: T): CapabilityResult<CapabilityApiMap[T]>;
}
```

---

## Branded Type Factories

| Factory | Signature | Constraints |
|---------|-----------|-------------|
| `createSessionId` | `(value: string) => SessionId` | Non-empty string |
| `createLevelId` | `(value: string) => LevelId` | Non-empty string |
| `createDifficulty` | `(value: number) => Difficulty` | Integer 1–10 |
| `createTimestamp` | `(ms?: number) => Timestamp` | Defaults to `Date.now()` |
| `createDuration` | `(ms: number) => DurationMs` | Non-negative integer |

**Examples:**

```typescript
const sessionId = createSessionId('sess-abc-123');
const levelId = createLevelId('level-1');
const difficulty = createDifficulty(5);      // Must be 1-10
const timestamp = createTimestamp();          // Current time
const duration = createDuration(5000);        // 5000ms
```

---

## Type Guards

| Guard | Signature | Description |
|-------|-----------|-------------|
| `isValidSessionId` | `(value: unknown) => value is string` | Check valid session ID |
| `isValidLevelId` | `(value: unknown) => value is string` | Check valid level ID |
| `isValidDifficulty` | `(value: unknown) => value is number` | Check valid difficulty (1-10) |
| `isValidDuration` | `(value: unknown) => value is number` | Check valid duration (≥0) |

**Example:**

```typescript
if (isValidDifficulty(userInput)) {
  const difficulty = createDifficulty(userInput);
}
```

---

## State Hooks

### useSaveGameState

Create a function to save persistent state.

```typescript
function useSaveGameState(
  emit: (event: GameEvent) => void,
  schemaVersion: number
): (state: unknown) => void
```

---

### useGameState

Load saved state with fallback and optional validation.

```typescript
function useGameState<TState>(
  savedState: TState | undefined,
  defaultState: TState,
  validator?: (state: unknown) => state is TState
): TState
```

---

### useAutoSaveState

State that automatically saves on every change.

```typescript
function useAutoSaveState<TState>(
  emit: (event: GameEvent) => void,
  schemaVersion: number,
  initialState: TState
): [TState, (updater: TState | ((prev: TState) => TState)) => void]
```

---

### createStateMigrator

Create a state migrator for schema upgrades.

```typescript
function createStateMigrator(
  migrations: Record<number, (state: unknown) => unknown>
): (state: unknown, fromVersion: number, toVersion: number) => unknown
```

---

## Event Types

### Session Events

| Event | Description | Required Fields |
|-------|-------------|-----------------|
| `SESSION_STARTED` | Session began | `sessionId` |
| `SESSION_ENDED` | Session completed | `sessionId`, `reason`, `totalDurationMs` |
| `SESSION_ABORTED` | Session terminated abnormally | `sessionId`, `reason`, `durationBeforeAbortMs` |

### Progression Events

| Event | Description | Required Fields |
|-------|-------------|-----------------|
| `LEVEL_STARTED` | Level began | `levelId`, `attemptNumber`, `difficulty` |
| `LEVEL_COMPLETED` | Level finished successfully | `levelId`, `attemptNumber`, `durationMs`, `difficulty` |
| `LEVEL_FAILED` | Level failed | `levelId`, `attemptNumber`, `durationMs`, `difficulty` |
| `CHECKPOINT_REACHED` | Checkpoint hit | `levelId`, `checkpointId`, `elapsedMs` |

### Performance Events

| Event | Description | Fields (all optional) |
|-------|-------------|----------------------|
| `PERFORMANCE_REPORTED` | Performance metrics | `accuracy`, `reactionTimeMs`, `errorCount`, `hintsUsed`, `streakLength`, `successRate`, `itemsCompleted`, `levelId` |

### Time Events

| Event | Description | Required Fields |
|-------|-------------|-----------------|
| `ACTIVE_TIME_REPORTED` | Time tracking | `activeDurationMs` |

### Friction Events

| Event | Description | Required Fields |
|-------|-------------|-----------------|
| `FRICTION_REPORTED` | Difficulty claim | `claimedDifficulty`, `cognitiveLoadType` |

### Error Events

| Event | Description | Required Fields |
|-------|-------------|-----------------|
| `ERROR_MADE` | Individual error | `errorType` |
| `FAILURE_OCCURRED` | Level failure | `failureType` |

### State Events

| Event | Description | Required Fields |
|-------|-------------|-----------------|
| `SAVE_GAME_STATE` | Persist state | `stateBlob`, `schemaVersion` |

### User Events

| Event | Description | Required Fields |
|-------|-------------|-----------------|
| `USER_SIGNAL` | User self-report | `signalType` |

### Dev Events

| Event | Description | Notes |
|-------|-------------|-------|
| `DEV_LOG` | Debug logging | **Stripped in production** |

---

## Dev Tooling

> [!NOTE]
> Import from `@secondsuntech/games-sdk/dev` — tree-shaken in production.

### createDevHarness

```typescript
function createDevHarness(config: DevHarnessConfig): DevHarness

interface DevHarness {
  context: GameContext;
  emit: (event: GameEvent) => void;
  capabilities: CapabilityGuard;
  inspector: EventInspector;
  setContextState(state: ContextState): void;
  updateContext(options: ContextOptions): void;
  getSessionId(): SessionId | undefined;
  reset(): void;
}
```

---

### createEventInspector

```typescript
function createEventInspector(): EventInspector

interface EventInspector {
  capture(event: EmittedEvent): void;
  getHistory(): readonly EmittedEvent[];
  filterByType(type: string): readonly EmittedEvent[];
  getStats(): EventStats;
  clear(): void;
  toJSON(): string;
  subscribe(handler: (event: EmittedEvent) => void): () => void;
}
```

---

### Mock Context Generators

```typescript
function createMockInitialContext(metadata, options?): InitialContext
function createMockInSessionContext(metadata, options?): InSessionContext
function createMockSessionEndedContext(metadata, options?): SessionEndedContext
function createMockContext(state, metadata, options?): GameContext
```

---

### Mock Capability APIs

```typescript
const createMockCapabilityApi: CapabilityApiFactory    // Logs to console
const createNoOpCapabilityApi: CapabilityApiFactory   // Silent no-ops
```

---

## Capability APIs

### AudioCapabilityApi

```typescript
interface AudioCapabilityApi {
  playSound(soundId: string, options?: AudioPlayOptions): void;
  stopSound(soundId: string): void;
  stopAllSounds(): void;
}

interface AudioPlayOptions {
  volume?: number;  // 0-1, default 1
  loop?: boolean;   // default false
}
```

---

### HapticsCapabilityApi

```typescript
interface HapticsCapabilityApi {
  trigger(pattern: HapticPattern): void;
}

type HapticPattern = 'light' | 'medium' | 'heavy' | 'success' | 'error' | 'selection';
```

---

### TimersCapabilityApi

```typescript
interface TimersCapabilityApi {
  now(): number;                                    // Sub-millisecond precision
  setTimeout(callback: () => void, delayMs: number): number;
  clearTimeout(timerId: number): void;
}
```

---

### SensorsCapabilityApi

```typescript
interface SensorsCapabilityApi {
  onAccelerometer(callback: (data: AccelerometerData) => void): () => void;
  onGyroscope(callback: (data: GyroscopeData) => void): () => void;
}

interface AccelerometerData {
  x: number;
  y: number;
  z: number;
  timestamp: number;
}
```

---

### AnimationsCapabilityApi

```typescript
interface AnimationsCapabilityApi {
  requestAnimationFrame(callback: (timestamp: number) => void): number;
  cancelAnimationFrame(frameId: number): void;
}
```

---

## Error Classes

| Error | Cause | Resolution |
|-------|-------|------------|
| `BrandedTypeError` | Base class for type errors | — |
| `InvalidDifficultyError` | Difficulty not 1-10 integer | Use value 1-10 |
| `InvalidDurationError` | Duration not non-negative integer | Use value ≥ 0 |
| `InvalidSessionIdError` | Session ID is empty | Provide non-empty string |
| `InvalidLevelIdError` | Level ID is empty | Provide non-empty string |
| `CapabilityNotDeclaredError` | Requesting undeclared capability | Add to metadata |
| `CapabilityDeniedError` | Capability unavailable | Check `isAvailable` first |
