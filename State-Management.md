# 💾 State Management

The SDK provides two types of state management, each with distinct characteristics and use cases.

---

## 📊 Two Types of State

| Type | Managed By | Lifecycle | Platform Visibility | Use For |
|------|------------|-----------|---------------------|---------|
| **Ephemeral** | React hooks | Current session only | None | UI state, animations, temp data |
| **Persistent** | SDK events | Across sessions | Opaque blob | High scores, unlocks, settings |

---

## 🔄 State Lifecycle

```mermaid
flowchart LR
    subgraph Session1["Session 1"]
        E1["Ephemeral State"]
        P1["Persistent State"]
    end
    
    subgraph Session2["Session 2"]
        E2["New Ephemeral State"]
        P2["Same Persistent State"]
    end
    
    E1 -.->|"❌ Lost"| X["Gone"]
    P1 -->|"✅ Saved"| P2
    
    style E1 fill:#5a3d3d,stroke:#f87171
    style E2 fill:#5a3d3d,stroke:#f87171
    style P1 fill:#2d5a3d,stroke:#4ade80
    style P2 fill:#2d5a3d,stroke:#4ade80
    style X fill:#333,stroke:#666
```

---

## ⚡ Ephemeral State

For UI state that only matters during the current session.

```typescript
import { useState, useReducer, useRef, useCallback, useMemo } from '@secondsuntech/games-sdk';

function MyGame() {
  // Current card being displayed
  const [currentCard, setCurrentCard] = useState(0);
  
  // Animation progress
  const [progress, setProgress] = useState(0);
  
  // Selection state
  const [selected, setSelected] = useState<Set<string>>(new Set());
  
  // ⚠️ All of this is LOST when session ends — that's fine!
}
```

### ✅ Use For:

| Use Case | Example |
|----------|---------|
| Current UI state | Which screen is showing |
| Animation timers | Progress bars, transitions |
| Selection/hover states | What's highlighted |
| Temporary calculations | Intermediate results |

### ❌ Don't Use For:

| Avoid | Why |
|-------|-----|
| High scores | Lost on session end |
| Unlocked content | User loses progress |
| User preferences | Settings reset each time |

---

## 💎 Persistent State

For state that should survive across sessions.

### Basic Pattern

```typescript
import { useSaveGameState, useGameState } from '@secondsuntech/games-sdk';
import type { GameRenderProps } from '@secondsuntech/games-sdk';

// Define your state shape
interface MyGameState {
  highScore: number;
  unlockedLevels: number[];
  settings: { difficulty: 'easy' | 'hard' };
}

function MyGame({ emit, context }: GameRenderProps<MyGameState>) {
  // 📥 Load saved state with fallback for first-time players
  const state = useGameState(
    context.savedGameState,
    { 
      highScore: 0, 
      unlockedLevels: [1], 
      settings: { difficulty: 'easy' } 
    }
  );
  
  // 📤 Create save function
  const saveState = useSaveGameState(emit, 1);  // schemaVersion: 1
  
  const handleLevelComplete = (score: number) => {
    if (score > state.highScore) {
      saveState({
        ...state,
        highScore: score,
      });
    }
  };
}
```

### Auto-Save Pattern

For state that should save on every change:

```typescript
import { useAutoSaveState } from '@secondsuntech/games-sdk';

function MyGame({ emit, context }: GameRenderProps<MyGameState>) {
  // State automatically saved on every change
  const [state, setState] = useAutoSaveState(
    emit,
    1,  // schemaVersion
    context.savedGameState ?? { score: 0 }
  );
  
  const handleScore = () => {
    setState(s => ({ ...s, score: s.score + 10 }));
    // ^ SAVE_GAME_STATE event emitted automatically!
  };
}
```

> [!TIP]
> Use auto-save for games where every state change matters (puzzle progress, etc.).
> Use manual save for major milestones (level completion, achievements).

### Manual Validation

For type-safe state loading with validation:

```typescript
import { useGameState } from '@secondsuntech/games-sdk';

// Type guard for state validation
function isMyGameState(state: unknown): state is MyGameState {
  if (typeof state !== 'object' || state === null) return false;
  const s = state as Record<string, unknown>;
  return (
    typeof s.highScore === 'number' &&
    Array.isArray(s.unlockedLevels)
  );
}

function MyGame({ context }: GameRenderProps<MyGameState>) {
  // Validate saved state with type guard
  const state = useGameState(
    context.savedGameState,
    { highScore: 0, unlockedLevels: [1] },  // Fallback
    isMyGameState  // Validator
  );
  
  // state is guaranteed to match MyGameState
}
```

---

## 🔀 State Migration

Games own their state schema and are responsible for migrations.

```typescript
import { createStateMigrator } from '@secondsuntech/games-sdk';

// Define migrations between versions
const migrate = createStateMigrator({
  // Version 1 → 2: Add settings field
  2: (old: unknown) => ({
    ...(old as { highScore: number }),
    settings: { difficulty: 'easy' },  // New default
  }),
  
  // Version 2 → 3: Rename field
  3: (old: unknown) => {
    const { oldField, ...rest } = old as { oldField: string };
    return { ...rest, newField: oldField };
  },
});

// Apply migrations
const currentVersion = 3;
const migratedState = migrate(
  context.savedGameState,
  savedSchemaVersion,  // From saved state
  currentVersion
);
```

```mermaid
flowchart LR
    V1["v1 state"] -->|"migration 2"| V2["v2 state"]
    V2 -->|"migration 3"| V3["v3 state ✅"]
```

---

## ⚠️ Size Limits

> [!WARNING]
> Maximum state blob size: **~1MB**
> 
> Large save events may be silently dropped.

| Constraint | Limit |
|------------|-------|
| Max size | ~1MB |
| Format | JSON-serializable |
| Schema ownership | Game |

---

## ✅ Best Practices

### 1. Keep It Small

```typescript
// ✅ Good — minimal, essential data
saveState({ 
  highScore: 1000, 
  unlockedLevels: [1, 2, 3] 
});

// ❌ Bad — too much data
saveState({
  allMoveHistory: [...hugeArray],
  replayBuffers: [...moreHugeData],
  tempCalculations: [...],
});
```

### 2. Save at Logical Points

```typescript
// ✅ Good — save at meaningful boundaries
handleLevelComplete() { saveState(...); }
handleUnlock() { saveState(...); }
handleSettingsChange() { saveState(...); }

// ❌ Bad — too frequent
onAnimationFrame() { saveState(...); }  // Way too much!
onClick() { saveState(...); }           // Probably too much
```

### 3. Always Provide Defaults

```typescript
// ✅ Handle missing or invalid state gracefully
const state = useGameState(
  context.savedGameState,
  defaultState,   // Always have a fallback
  validateState   // And validate
);

// ✅ First-time users get sensible defaults
// ✅ Corrupted state recovers gracefully
```

### 4. Version Your Schema

```typescript
// Always increment when schema changes
saveState({
  ...state,
  schemaVersion: 2,  // Bump when structure changes
});
```

---

## 📊 Comparison: Auto-Save vs Manual Save

| Aspect | Auto-Save | Manual Save |
|--------|-----------|-------------|
| Trigger | Every `setState` | Explicit `saveState()` call |
| Use case | Continuous progress | Major milestones |
| Volume | Higher | Lower |
| Control | Less | More |

---

## ⏭️ Next Steps

| Topic | Description |
|-------|-------------|
| [[Game Context]] | Context types and lifecycle |
| [[Developer Tooling]] | Testing state locally |
| [[Best Practices]] | More patterns and tips |
