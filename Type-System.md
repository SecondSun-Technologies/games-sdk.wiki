# 🔐 Type System

The Games SDK uses a strict type system with **branded types** and **runtime validation** to prevent common bugs at compile time.

---

## 🎯 Why Branded Types?

TypeScript uses *structural typing*—if two types have the same shape, they're interchangeable. This can lead to subtle bugs:

```typescript
// ❌ Without branded types — DANGEROUS!
function startLevel(levelId: string, sessionId: string) { ... }

// Oops! Arguments are swapped but TypeScript doesn't catch it
startLevel(sessionId, levelId);  // Compiles fine! 💥
```

```typescript
// ✅ With branded types — SAFE!
function startLevel(levelId: LevelId, sessionId: SessionId) { ... }

// TypeScript catches the mistake at compile time
startLevel(sessionId, levelId);  // ❌ Type error!
```

> [!IMPORTANT]
> Branded types add **nominal typing** to TypeScript's structural type system. Different branded types are incompatible even if they have the same underlying shape.

---

## 📋 Available Branded Types

| Type | Description | Constraints | Factory |
|------|-------------|-------------|---------|
| `SessionId` | Unique session identifier | Non-empty string | `createSessionId(value)` |
| `LevelId` | Stable level identifier | Non-empty string | `createLevelId(value)` |
| `Difficulty` | Difficulty scale | Integer 1–10 | `createDifficulty(value)` |
| `Timestamp` | Point in time | Milliseconds since epoch | `createTimestamp()` |
| `DurationMs` | Time duration | Non-negative integer | `createDuration(value)` |

---

## 🏭 Creating Branded Types

Factory functions are the **only** valid way to create branded types:

```typescript
import {
  createSessionId,
  createLevelId,
  createDifficulty,
  createTimestamp,
  createDuration,
} from '@secondsuntech/games-sdk';

// ✅ Correct usage
const sessionId = createSessionId('sess-abc-123');
const levelId = createLevelId('level-1');
const difficulty = createDifficulty(5);        // 1-10 integer
const timestamp = createTimestamp();           // Current time
const duration = createDuration(5000);         // 5000ms
```

> [!CAUTION]
> **Never cast directly to branded types!**
> 
> ```typescript
> // ❌ FORBIDDEN — Bypasses validation!
> const badId = 'sess-abc-123' as SessionId;
> ```

---

## ❌ Validation Errors

Factory functions throw descriptive errors on invalid input:

```typescript
// Difficulty validation
createDifficulty(0);    // ❌ InvalidDifficultyError: must be 1-10
createDifficulty(11);   // ❌ InvalidDifficultyError: must be 1-10
createDifficulty(5.5);  // ❌ InvalidDifficultyError: must be integer

// Duration validation
createDuration(-100);   // ❌ InvalidDurationError: must be non-negative
createDuration(5.5);    // ❌ InvalidDurationError: must be integer

// ID validation
createLevelId('');      // ❌ InvalidLevelIdError: cannot be empty
createSessionId('');    // ❌ InvalidSessionIdError: cannot be empty
```

---

## 🛡️ Type Guards

Check validity without throwing exceptions:

```typescript
import {
  isValidSessionId,
  isValidLevelId,
  isValidDifficulty,
  isValidDuration,
} from '@secondsuntech/games-sdk';

// Safe validation before creation
const userInput = getUserInput();

if (isValidDifficulty(userInput)) {
  // TypeScript knows `userInput` is a valid difficulty value
  const difficulty = createDifficulty(userInput);
  startLevel(difficulty);
} else {
  showError('Please enter a number from 1 to 10');
}
```

---

## 📊 Factory vs Casting Comparison

| Approach | Validation | Type Safety | Recommended |
|----------|------------|-------------|-------------|
| `createSessionId(value)` | ✅ Runtime check | ✅ Compile-time | ✅ **Yes** |
| `value as SessionId` | ❌ None | ⚠️ Unsafe | ❌ **Never** |

---

## 📐 Metadata Types

### GameMetadata

```typescript
interface GameMetadata {
  readonly id: string;                        // Unique identifier (reverse domain)
  readonly name: string;                      // Display name
  readonly version: string;                   // Semver (e.g., "1.0.0")
  readonly categories: readonly GameCategory[];
  readonly recommendedSessionDurationMs: number;
  readonly capabilities: readonly Capability[];
  readonly stateSchemaVersion: number;
}
```

### GameCategory

```typescript
type GameCategory =
  | 'memory'      // 🧠 Memory and recall
  | 'focus'       // 🎯 Attention and concentration
  | 'speed'       // ⚡ Processing speed
  | 'regulation'  // 🧘 Emotional regulation
  | 'planning'    // 📋 Executive function
  | 'flexibility' // 🔄 Cognitive flexibility
```

---

## 🎮 Context Types

The game context is a discriminated union based on lifecycle state:

```typescript
type GameContext =
  | InitialContext      // state: 'INITIAL'
  | InSessionContext    // state: 'IN_SESSION'
  | SessionEndedContext // state: 'ENDED'
```

See [[Game Context]] for complete details.

---

## ✅ Best Practices

### 1. Create at Boundaries

Validate and create branded types at the *entry point* of data:

```typescript
// ✅ Create branded types at the boundary
function handleLevelSelect(rawLevelId: string) {
  const levelId = createLevelId(rawLevelId);  // Validate here
  startLevel(levelId);                         // Pass typed value
}

// ❌ Don't pass raw strings through your codebase
function startLevel(levelId: string) { ... }  // Lost type safety
```

### 2. Never Cast

```typescript
// ❌ NEVER do this — bypasses all validation
const sessionId = someString as SessionId;

// ✅ ALWAYS use factories
const sessionId = createSessionId(someString);
```

### 3. Let TypeScript Help

The compiler catches mistakes at build time:

```typescript
emit({
  type: 'LEVEL_COMPLETED',
  levelId: sessionId,  // ❌ Type error: SessionId is not LevelId
  durationMs: duration,
});
```

> [!TIP]
> **Trust the types.** If TypeScript complains, there's usually a real bug hiding.

---

## ⏭️ Next Steps

| Topic | Description |
|-------|-------------|
| [[Event System]] | How events use branded types |
| [[Capabilities]] | Capability types and guards |
| [[Game Context]] | Context types and lifecycle |
