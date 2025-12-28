# ❓ FAQ

Frequently asked questions about the Games SDK.

---

## 📋 Quick Navigation

- [General](#general)
- [Events](#events)
- [Capabilities](#capabilities)
- [State](#state)
- [Types](#types)
- [Development](#development)
- [Troubleshooting](#troubleshooting)

---

## General

<details>
<summary><strong>🤔 Why can't games calculate scores?</strong></summary>

Games emit observations; the platform calculates scores. This ensures:

| Benefit | Explanation |
|---------|-------------|
| **Consistency** | All games scored by the same algorithms |
| **Tamper-resistance** | Games can't inflate scores |
| **Evolvability** | Platform can improve scoring without updating games |

</details>

<details>
<summary><strong>🤔 Why are events fire-and-forget?</strong></summary>

If games could await event delivery:
- They could block on network issues
- They could make decisions based on platform responses
- They'd have authority they shouldn't have

Fire-and-forget keeps games **stateless** and **unprivileged**.

</details>

<details>
<summary><strong>🤔 What happens to invalid events?</strong></summary>

| Mode | Behavior |
|------|----------|
| **Development** | Console error + dropped |
| **Production** | Silently dropped |

Your game continues either way. Invalid events just don't reach the platform.

</details>

---

## Events

<details>
<summary><strong>📊 My accuracy is 1.0000001, will it be rejected?</strong></summary>

**No.** Analytics fields like `accuracy` and `successRate` are **clamped** to [0, 1], not rejected.

In development, you'll see a warning. In production, it's silently clamped.

</details>

<details>
<summary><strong>📊 How many events should I emit per session?</strong></summary>

| Count | Assessment |
|-------|------------|
| **10–50** | ✅ Healthy |
| **100+** | ⚠️ Too chatty — reconsider granularity |
| **1–2** | ⚠️ Not enough signal — add more observations |

Emit at **logical boundaries** (level start, level end, checkpoints) rather than every click or frame.

</details>

<details>
<summary><strong>📊 What's the difference between LEVEL_FAILED and ERROR_MADE?</strong></summary>

| Event | Granularity | When to Use |
|-------|-------------|-------------|
| `ERROR_MADE` | Individual | Each mistake during play |
| `LEVEL_FAILED` | Aggregate | Level termination due to failure |

You might emit many `ERROR_MADE` events before one `LEVEL_FAILED`.

</details>

---

## Capabilities

<details>
<summary><strong>⚙️ Why was my capability denied?</strong></summary>

Common reasons:

| Reason | Example |
|--------|---------|
| User preference | App muted |
| Device limitation | No vibration motor |
| Platform mode | Quiet hours active |
| System state | Battery saver on |
| Permission | Sensor access denied |

Check `unavailableReason` for details:

```typescript
const haptics = getCapability('haptics');
if (!haptics.isAvailable) {
  console.log('Denied:', haptics.unavailableReason);
}
```

</details>

<details>
<summary><strong>⚙️ What happens if I call a denied capability?</strong></summary>

**Nothing.** The API is a no-op wrapper. Methods do nothing but won't throw.

This makes it safe to call without checking, but you should check for proper UX (e.g., to show visual feedback instead).

</details>

<details>
<summary><strong>⚙️ Why must I declare capabilities in metadata?</strong></summary>

Explicit declaration:
- ✅ Prevents "works on my machine" bugs
- ✅ Lets platform allocate resources
- ✅ Makes requirements clear for review
- ✅ Enables static analysis

</details>

---

## State

<details>
<summary><strong>💾 How big can savedGameState be?</strong></summary>

Maximum **~1MB**. Keep it minimal.

> [!WARNING]
> Large save events may be silently dropped.

</details>

<details>
<summary><strong>💾 When should I save state?</strong></summary>

At **logical breakpoints**:
- ✅ Level completion
- ✅ Unlocking content
- ✅ Significant achievements
- ✅ Settings changes

**Not** every frame, click, or animation step.

</details>

<details>
<summary><strong>💾 What if saved state is corrupted?</strong></summary>

Always provide a default fallback:

```typescript
const state = useGameState(
  context.savedGameState,
  defaultState,  // ← Fallback for new users or corruption
  validateState  // ← Type guard validator
);
```

</details>

---

## Types

<details>
<summary><strong>🔐 Why can't I cast to branded types?</strong></summary>

Direct casting bypasses validation:

```typescript
// ❌ This could be invalid — no runtime check!
const bad = '' as SessionId;

// ✅ This validates at runtime
const good = createSessionId('valid-id');
```

</details>

<details>
<summary><strong>🔐 What if createDifficulty throws?</strong></summary>

Catch it at the **input boundary**, not throughout your code:

```typescript
function handleDifficultySelect(raw: number) {
  try {
    const difficulty = createDifficulty(raw);
    startLevel(difficulty);
  } catch (e) {
    showError('Please select a number from 1 to 10');
  }
}
```

</details>

---

## Development

<details>
<summary><strong>🛠️ How do I test locally without the platform?</strong></summary>

Use the dev harness:

```typescript
import { createDevHarness } from '@secondsuntech/games-sdk/dev';

const harness = createDevHarness({ 
  metadata,
  logEvents: true,  // See all events in console
});

<MyGame context={harness.context} emit={harness.emit} />
```

</details>

<details>
<summary><strong>🛠️ Are dev tools included in production builds?</strong></summary>

**No.** The `/dev` import path is tree-shaken in production builds.

```typescript
// This import is removed in production
import { createDevHarness } from '@secondsuntech/games-sdk/dev';
```

</details>

<details>
<summary><strong>🛠️ How do I see emitted events?</strong></summary>

**Option 1:** Enable logging

```typescript
const harness = createDevHarness({ 
  metadata, 
  logEvents: true  // ← Logs to console
});
```

**Option 2:** Use the inspector

```typescript
console.log(harness.inspector.getHistory());
console.log(harness.inspector.getStats());
```

</details>

---

## Troubleshooting

<details>
<summary><strong>❌ TypeScript says my capability isn't declared</strong></summary>

Add it to **both** places:

```typescript
const game = createGame({
  metadata: {
    capabilities: ['audio'],  // ← Here in metadata
  },
  capabilities: ['audio'],    // ← AND here in config
  render: MyGame,
});
```

</details>

<details>
<summary><strong>❌ My events aren't being captured</strong></summary>

Checklist:
1. ✅ Using `harness.emit`, not a custom mock?
2. ✅ Set `logEvents: true`?
3. ✅ Check `harness.inspector.getHistory()` directly?

```typescript
const harness = createDevHarness({
  metadata,
  logEvents: true,
});

// After some interaction...
console.log(harness.inspector.getHistory());
```

</details>

<details>
<summary><strong>❌ State isn't persisting between sessions</strong></summary>

Checklist:
1. ✅ Emitting `SAVE_GAME_STATE` events?
2. ✅ Schema version matches between save and load?
3. ✅ State structure is valid and JSON-serializable?

```typescript
// Verify you're saving
const saveState = useSaveGameState(emit, 1);  // schemaVersion: 1
saveState({ highScore: 100 });

// Verify you're loading
const state = useGameState(
  context.savedGameState,
  defaultState
);
```

</details>

<details>
<summary><strong>❌ Context always shows INITIAL state</strong></summary>

Use `setContextState` on the harness:

```typescript
const harness = createDevHarness({ metadata });
harness.setContextState('IN_SESSION');  // ← Switch to active session
```

</details>

---

## ⏭️ More Resources

| Topic | Description |
|-------|-------------|
| [[Home]] | Back to documentation home |
| [[API Reference]] | Complete API documentation |
| [[Best Practices]] | Guidelines and patterns |
| [[Developer Tooling]] | Testing tools |
