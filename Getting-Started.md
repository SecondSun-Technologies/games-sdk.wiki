# 🚀 Getting Started

Get up and running with the SecondSun Games SDK in minutes.

---

## 📋 Prerequisites

> [!IMPORTANT]
> Ensure you have the following installed before proceeding:

| Requirement | Minimum Version | Notes |
|-------------|-----------------|-------|
| **Node.js** | 18+ | [Download](https://nodejs.org/) |
| **React** | 18+ | Included as peer dependency |
| **TypeScript** | 5.3+ | Strict mode required |

---

## 📦 Installation

```bash
npm install @secondsuntech/games-sdk
```

Or with your preferred package manager:

```bash
# Yarn
yarn add @secondsuntech/games-sdk

# pnpm
pnpm add @secondsuntech/games-sdk
```

---

## 🎯 What You'll Build

By the end of this guide, you'll have:

- ✅ A fully functional game component
- ✅ Proper event emission
- ✅ Context state handling
- ✅ Local development setup

---

## 🛠️ Your First Game

### Step 1: Create the Game Component

Create a new file `MyGame.tsx`:

```typescript
import type { GameRenderProps } from '@secondsuntech/games-sdk';
import { View, Text, Button, Stack } from '@secondsuntech/games-sdk/ui';

// Define your persistent state shape (if any)
interface MyGameState {
  highScore: number;
}

function MyGame({ context, emit }: GameRenderProps<MyGameState>) {
  // 🔍 Always check context state first
  if (context.state !== 'IN_SESSION') {
    return (
      <View padding="lg">
        <Text size="heading">Welcome!</Text>
        <Text>Waiting for session to start...</Text>
      </View>
    );
  }

  // ✅ Now we know we're in an active session
  const handleSuccess = () => {
    // Emit an observation about what happened
    emit({
      type: 'PERFORMANCE_REPORTED',
      accuracy: 1.0,
      streakLength: 1,
      reactionTimeMs: 250,
    });
  };

  return (
    <Stack direction="vertical" spacing="md" padding="lg">
      <Text size="heading">My First Game</Text>
      <Text>Session: {context.sessionId}</Text>
      <Button onPress={handleSuccess}>
        I did it! 🎉
      </Button>
    </Stack>
  );
}

export default MyGame;
```

> [!TIP]
> The `emit` function is **fire-and-forget**. It never throws, never blocks, and never returns a value. Just call it and move on.

---

### Step 2: Register the Game

Create `index.ts` to register your game with the platform:

```typescript
import { createGame } from '@secondsuntech/games-sdk';
import MyGame from './MyGame';

export const game = createGame({
  metadata: {
    // Unique identifier (reverse domain notation)
    id: 'com.mycompany.my-first-game',
    
    // Display name shown to users
    name: 'My First Game',
    
    // Semantic version
    version: '1.0.0',
    
    // Cognitive categories this game targets
    categories: ['memory'],
    
    // Suggested session length (5 minutes)
    recommendedSessionDurationMs: 300000,
    
    // Platform features you'll use
    capabilities: [],
    
    // Version of your save state schema
    stateSchemaVersion: 1,
  },
  capabilities: [],
  render: MyGame,
});
```

> [!NOTE]
> The `id` should follow reverse domain notation (e.g., `com.yourcompany.game-name`) and must be unique across the platform.

---

### Step 3: Test Locally with Dev Harness

The SDK provides a dev harness for local testing without the platform:

```typescript
import { createDevHarness } from '@secondsuntech/games-sdk/dev';
import MyGame from './MyGame';
import { game } from './index';

// Create the harness with your game's metadata
const harness = createDevHarness({
  metadata: game.metadata,
  logEvents: true,  // 📝 Log all emitted events to console
  contextOptions: {
    savedGameState: { highScore: 100 },  // Mock saved state
  },
});

// Render your game with the harness
function DevApp() {
  return (
    <MyGame 
      context={harness.context} 
      emit={harness.emit} 
    />
  );
}

// 🔍 Inspect emitted events
console.log(harness.inspector.getStats());
console.log(harness.inspector.getHistory());
```

> [!TIP]
> Use `harness.setContextState('IN_SESSION')` to simulate different lifecycle states.

---

## 📁 Recommended Project Structure

```
my-game/
├── src/
│   ├── index.ts          # Game registration (createGame)
│   ├── MyGame.tsx        # Main game component
│   ├── components/       # Reusable UI components
│   │   ├── GameBoard.tsx
│   │   └── ScoreDisplay.tsx
│   ├── hooks/            # Custom React hooks
│   │   └── useGameLogic.ts
│   └── types/            # TypeScript types
│       └── state.ts
├── package.json
├── tsconfig.json
└── README.md
```

---

## ⚙️ TypeScript Configuration

> [!WARNING]
> The SDK requires strict TypeScript settings to ensure type safety with branded types.

Add these settings to your `tsconfig.json`:

```json
{
  "compilerOptions": {
    "strict": true,
    "exactOptionalPropertyTypes": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "noPropertyAccessFromIndexSignature": true
  }
}
```

| Setting | Why It Matters |
|---------|----------------|
| `strict` | Enables all strict type-checking options |
| `exactOptionalPropertyTypes` | Prevents `undefined` from being assigned to optional properties |
| `noUncheckedIndexedAccess` | Forces you to handle potentially undefined array/object access |
| `noImplicitReturns` | Ensures all code paths return a value |

---

## 🔧 Troubleshooting

<details>
<summary><strong>❓ Events not appearing in console?</strong></summary>

Make sure you:
1. Set `logEvents: true` in `createDevHarness`
2. Are using `harness.emit`, not a custom mock
3. Check `harness.inspector.getHistory()` directly

</details>

<details>
<summary><strong>❓ TypeScript errors with branded types?</strong></summary>

Never cast directly to branded types:
```typescript
// ❌ Don't do this
const id = 'my-id' as SessionId;

// ✅ Use the factory
const id = createSessionId('my-id');
```

</details>

<details>
<summary><strong>❓ Context always shows INITIAL?</strong></summary>

Use `harness.setContextState('IN_SESSION')` to simulate an active session:
```typescript
const harness = createDevHarness({ metadata });
harness.setContextState('IN_SESSION');
```

</details>

---

## ⏭️ Next Steps

Now that you have a working game, dive deeper:

| Topic | Description |
|-------|-------------|
| [[Core Concepts]] | Understand the SDK's philosophy and trust model |
| [[Event System]] | Learn about all available events |
| [[Capabilities]] | Request platform features (audio, haptics, etc.) |
| [[Developer Tooling]] | Advanced testing and debugging tools |
