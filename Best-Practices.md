# ✅ Best Practices

Guidelines and patterns for building great games with the SDK.

---

## 📡 Event Emission

### ✅ Do: Emit Observable Facts

```typescript
// ✅ Good — factual observations the platform can interpret
emit({
  type: 'PERFORMANCE_REPORTED',
  accuracy: 0.85,
  reactionTimeMs: 342,
  errorCount: 3,
});
```

### ❌ Don't: Emit Interpretations

```typescript
// ❌ Bad — these are conclusions, not facts
emit({ type: 'USER_IMPROVED', improvement: 15 });
emit({ type: 'SESSION_WAS_GOOD' });
emit({ type: 'AWARD_POINTS', points: 100 });
```

> [!TIP]
> Ask yourself: "Is this objectively measurable?" If yes, emit it. If it requires interpretation, let the platform handle it.

---

### ✅ Do: Emit at Logical Points

```typescript
// ✅ Good — meaningful boundaries and milestones
onLevelComplete() { emit({ type: 'LEVEL_COMPLETED', ... }); }
onCheckpoint() { emit({ type: 'CHECKPOINT_REACHED', ... }); }
onSessionEnd() { emit({ type: 'SESSION_ENDED', ... }); }
```

### ❌ Don't: Over-Emit

```typescript
// ❌ Bad — too granular, creates noise
onEveryClick() { emit(...); }
onEveryFrame() { emit(...); }
onMouseMove() { emit(...); }
```

| Events/Session | Assessment |
|----------------|------------|
| **10–50** | ✅ Healthy |
| **100+** | ⚠️ Too chatty |
| **1–2** | ⚠️ Not enough signal |

---

## ⚙️ Capability Usage

### ✅ Always Check Availability

```typescript
// ✅ Good — check before using
const haptics = getCapability('haptics');
if (haptics.isAvailable) {
  haptics.api.trigger('success');
}
showVisualFeedback();  // Always have a fallback
```

### ❌ Don't Assume Capabilities

```typescript
// ❌ Bad — assumes audio is available
getCapability('audio').api.playSound('click');
```

> [!WARNING]
> Capabilities can be denied for many reasons: user settings, device limitations, battery saver, quiet hours, etc.

---

## 💾 State Management

### ✅ Keep Persistent State Minimal

```typescript
// ✅ Good — only essential data
saveState({
  highScore: 1000,
  unlockedLevels: [1, 2, 3],
});

// ❌ Bad — too much data (may be dropped!)
saveState({
  allGameHistory: [...],      // Huge array
  replayBuffers: [...],       // More huge data
  tempCalculations: [...],    // Derived data
});
```

### ✅ Always Validate Loaded State

```typescript
// ✅ Good — validate with fallback
const state = useGameState(
  context.savedGameState,
  defaultState,    // Fallback for new users
  isValidState     // Type guard validator
);
```

> [!CAUTION]
> Never trust saved state blindly. It may be corrupted, from an old version, or missing entirely.

---

## ♿ Accessibility

### ✅ Respect User Preferences

```typescript
// ✅ Good — check and honor preferences
const { reduceMotion, fontScale, highContrast } = context.accessibilityPrefs;

return (
  <div style={{ fontSize: `${fontScale}rem` }}>
    {reduceMotion ? <StaticIndicator /> : <AnimatedIndicator />}
  </div>
);
```

### ✅ Provide Visual Alternatives

```typescript
// ✅ Good — multiple feedback channels
function onSuccess() {
  // Non-visual feedback (may be unavailable)
  if (haptics.isAvailable) haptics.api.trigger('success');
  if (audio.isAvailable) audio.api.playSound('ding');
  
  // Visual feedback (always works)
  showSuccessVisual();  // ← Never skip this
}
```

---

## ⚠️ Error Handling

### ✅ Let SDK Handle Validation

```typescript
// ✅ Good — SDK validates and clamps automatically
emit({
  type: 'PERFORMANCE_REPORTED',
  accuracy: calculatedValue,  // SDK clamps if out of range
});
```

### ❌ Don't Wrap emit() in try/catch

```typescript
// ❌ Unnecessary — emit() never throws
try {
  emit(event);
} catch (e) {
  // This never runs
}

// ✅ Just emit
emit(event);
```

---

## 🔐 Type Safety

### ✅ Use Branded Type Factories

```typescript
// ✅ Good — validated at creation
const levelId = createLevelId('level-1');
const difficulty = createDifficulty(5);

// ❌ Bad — bypasses validation
const levelId = 'level-1' as LevelId;
```

### ✅ Exhaust Switch Statements

```typescript
// ✅ Good — compiler catches missing cases
switch (context.state) {
  case 'INITIAL': return <Start />;
  case 'IN_SESSION': return <Play />;
  case 'ENDED': return <Results />;
  // TypeScript error if a case is missing!
}
```

---

## 🧪 Testing

### ✅ Use Dev Harness

```typescript
const harness = createDevHarness({
  metadata: myGameMetadata,
  logEvents: false,  // Quiet in tests
});

// Inspect emitted events
expect(harness.inspector.getHistory()).toHaveLength(1);
expect(harness.inspector.getHistory()[0].event.type).toBe('PERFORMANCE_REPORTED');
```

### ✅ Test All Context States

```typescript
it('renders start screen in INITIAL', () => {
  harness.setContextState('INITIAL');
  render(<MyGame context={harness.context} emit={harness.emit} />);
  expect(screen.getByText('Start')).toBeInTheDocument();
});

it('renders game in IN_SESSION', () => {
  harness.setContextState('IN_SESSION');
  render(<MyGame context={harness.context} emit={harness.emit} />);
  expect(screen.getByText('Playing')).toBeInTheDocument();
});

it('renders results in ENDED', () => {
  harness.setContextState('ENDED');
  render(<MyGame context={harness.context} emit={harness.emit} />);
  expect(screen.getByText('Results')).toBeInTheDocument();
});
```

---

## ⚡ Performance

### ✅ Batch State Updates

```typescript
// ✅ Good — single update, single re-render
setState(s => ({
  ...s,
  score: s.score + 10,
  streak: s.streak + 1,
}));

// ❌ Bad — multiple re-renders
setScore(score + 10);
setStreak(streak + 1);
```

### ✅ Memoize Heavy Computations

```typescript
import { useMemo } from '@secondsuntech/games-sdk';

// ✅ Good — only recalculates when items changes
const sortedItems = useMemo(
  () => expensiveSort(items),
  [items]
);
```

---

## 📋 Quick Reference

| Category | Do | Don't |
|----------|-----|-------|
| **Events** | Emit facts at boundaries | Emit interpretations or every frame |
| **Capabilities** | Check `isAvailable` first | Assume availability |
| **State** | Keep minimal, validate always | Store huge blobs |
| **Accessibility** | Respect preferences | Ignore `reduceMotion`, etc. |
| **Types** | Use factories, exhaust switches | Cast to branded types |
| **Testing** | Test all context states | Skip accessibility testing |
| **Performance** | Batch updates, memoize | Multiple setState calls |

---

## ⏭️ Next Steps

| Topic | Description |
|-------|-------------|
| [[FAQ]] | Common questions |
| [[API Reference]] | Complete API |
| [[Home]] | Back to home |
