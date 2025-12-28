# 🎮 Game Context

The `GameContext` represents the current state of the game's lifecycle. It's a discriminated union that tells you exactly what phase of the session you're in.

---

## 🔄 Context States

```mermaid
stateDiagram-v2
    [*] --> INITIAL: Game loaded
    INITIAL --> IN_SESSION: Platform creates session
    IN_SESSION --> ENDED: Session completes
    ENDED --> INITIAL: Play again
    ENDED --> [*]: Exit
    
    INITIAL: 🏠 Start Screen
    INITIAL: Show menu & instructions
    
    IN_SESSION: 🎯 Active Gameplay
    IN_SESSION: Emit events & play
    
    ENDED: 🏆 Results Screen
    ENDED: Show summary
```

---

## 📋 Context Union

```typescript
type GameContext =
  | InitialContext      // state: 'INITIAL'
  | InSessionContext    // state: 'IN_SESSION'
  | SessionEndedContext // state: 'ENDED'
```

> [!IMPORTANT]
> Always use exhaustive switch statements to handle all states. TypeScript will catch missing cases.

```typescript
switch (context.state) {
  case 'INITIAL':
    return <StartScreen metadata={context.metadata} />;
  case 'IN_SESSION':
    return <GamePlay session={context} />;
  case 'ENDED':
    return <Results summary={context.sessionSummary} />;
  // TypeScript error if a case is missing!
}
```

---

## 🏠 InitialContext

**Pre-session state.** User hasn't started playing yet.

```typescript
interface InitialContext {
  readonly state: 'INITIAL';
  readonly metadata: GameMetadata;
  readonly accessibilityPrefs: AccessibilityPrefs;
  readonly themeMode: 'light' | 'dark';
  readonly orgConfig: OrgConfig;
}
```

| Property | Description |
|----------|-------------|
| `metadata` | Your game's metadata |
| `accessibilityPrefs` | User's accessibility settings |
| `themeMode` | Current theme preference |
| `orgConfig` | Organization configuration |

### Use For:

- 🎬 Start screen / main menu
- 📖 Game instructions
- ⚙️ Settings preview

---

## 🎯 InSessionContext

**Active gameplay.** User is playing.

```typescript
interface InSessionContext {
  readonly state: 'IN_SESSION';
  readonly sessionId: SessionId;
  readonly startTime: Timestamp;
  readonly metadata: GameMetadata;
  readonly progression: ProgressionSnapshot;
  readonly accessibilityPrefs: AccessibilityPrefs;
  readonly themeMode: 'light' | 'dark';
  readonly orgConfig: OrgConfig;
  readonly savedGameState?: unknown;  // Previously saved state
}
```

| Property | Description |
|----------|-------------|
| `sessionId` | Unique identifier for this session |
| `startTime` | When the session started |
| `progression` | User's overall progress |
| `savedGameState` | Previously saved game state |

> [!TIP]
> The `savedGameState` property contains your game's previously saved data. Use the `useGameState` hook to load it with proper defaults and validation.

---

## 🏆 SessionEndedContext

**Post-session state.** Session is complete.

```typescript
interface SessionEndedContext {
  readonly state: 'ENDED';
  readonly sessionId: SessionId;
  readonly sessionDurationMs: DurationMs;
  readonly sessionSummary?: SessionSummary;
}
```

| Property | Description |
|----------|-------------|
| `sessionId` | Identifier of the completed session |
| `sessionDurationMs` | Total session duration |
| `sessionSummary` | Platform-calculated summary |

### Use For:

- 📊 Results screen
- 🎉 Session summary
- 🔄 "Play again" option

---

## 📦 Supporting Types

### AccessibilityPrefs

```typescript
interface AccessibilityPrefs {
  readonly reduceMotion: boolean;
  readonly highContrast: boolean;
  readonly fontScale: number;
  readonly screenReaderActive: boolean;
  readonly largerTouchTargets: boolean;
  readonly colorBlindMode: 'none' | 'protanopia' | 'deuteranopia' | 'tritanopia';
}
```

| Property | Default | Description |
|----------|---------|-------------|
| `reduceMotion` | `false` | Minimize animations |
| `highContrast` | `false` | Increase contrast |
| `fontScale` | `1.0` | Font size multiplier |
| `screenReaderActive` | `false` | Screen reader in use |
| `largerTouchTargets` | `false` | Bigger touch areas |
| `colorBlindMode` | `'none'` | Color blindness adaptation |

> [!WARNING]
> **Respect accessibility preferences.** Ignoring them creates a poor experience for users who need them.

```typescript
function MyGame({ context }: GameRenderProps) {
  const { reduceMotion, fontScale, highContrast } = context.accessibilityPrefs;
  
  return (
    <div 
      style={{ 
        fontSize: `${fontScale}rem`,
        filter: highContrast ? 'contrast(1.2)' : undefined,
      }}
    >
      {reduceMotion ? (
        <StaticIndicator />
      ) : (
        <AnimatedIndicator />
      )}
    </div>
  );
}
```

---

### ProgressionSnapshot

User's overall progress across all sessions.

```typescript
interface ProgressionSnapshot {
  readonly currentLevel: number;
  readonly totalLevels?: number;
  readonly sessionsPlayed: number;
  readonly totalPlayTimeMs: DurationMs;
  readonly bestScores?: Record<string, number>;
  readonly completionCount: number;
}
```

---

### SessionSummary

Platform-calculated summary of the session.

```typescript
interface SessionSummary {
  readonly activeTimeMs: DurationMs;
  readonly levelsAttempted: number;
  readonly levelsCompleted: number;
  readonly finalAccuracy?: number;
  readonly averageReactionTimeMs?: number;
}
```

---

### OrgConfig

Organization/platform configuration.

```typescript
interface OrgConfig {
  readonly orgName: string;
  readonly enableCompetitiveFeatures: boolean;
  readonly customBranding?: {
    readonly primaryColor?: string;
    readonly logoUrl?: string;
  };
}
```

---

## 🔀 Common Patterns

### Type Narrowing

TypeScript automatically narrows the context type after checking `state`:

```typescript
function GamePlay({ context }: { context: GameContext }) {
  // Check state first
  if (context.state !== 'IN_SESSION') {
    return null;
  }
  
  // ✅ TypeScript knows context is InSessionContext here
  return <div>Session: {context.sessionId}</div>;
}
```

### Conditional Rendering

Full switch-based rendering:

```typescript
function MyGame({ context, emit }: GameRenderProps) {
  switch (context.state) {
    case 'INITIAL':
      return (
        <WelcomeScreen 
          metadata={context.metadata}
          theme={context.themeMode}
        />
      );
      
    case 'IN_SESSION':
      return (
        <GameBoard
          sessionId={context.sessionId}
          savedState={context.savedGameState}
          accessibility={context.accessibilityPrefs}
          emit={emit}
        />
      );
      
    case 'ENDED':
      return (
        <ResultsScreen
          duration={context.sessionDurationMs}
          summary={context.sessionSummary}
        />
      );
  }
}
```

### Quick Reference by State

| State | Key Properties | UI to Show |
|-------|----------------|------------|
| `INITIAL` | `metadata`, `accessibilityPrefs`, `themeMode` | Start screen, menu |
| `IN_SESSION` | `sessionId`, `startTime`, `savedGameState`, `progression` | Game UI, emit events |
| `ENDED` | `sessionDurationMs`, `sessionSummary` | Results, play again |

---

## ⏭️ Next Steps

| Topic | Description |
|-------|-------------|
| [[State Management]] | Using `savedGameState` |
| [[Event System]] | Session events |
| [[Developer Tooling]] | Mock contexts for testing |
