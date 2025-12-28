# 🎮 SecondSun Games SDK

<div align="center">

**Build cognitive wellness games for the SecondSun platform**

[![npm version](https://img.shields.io/npm/v/@secondsuntech/games-sdk.svg)](https://www.npmjs.com/package/@secondsuntech/games-sdk)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.3+-blue.svg)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-18+-61dafb.svg)](https://reactjs.org/)

</div>

---

## 📋 At a Glance

| Aspect | Description |
|--------|-------------|
| 🔒 **Unprivileged** | No direct data access, no persistence control—everything flows through the platform |
| 📊 **Stateless** | Platform manages all authoritative state; games are pure renderers |
| 👁️ **Observational** | Games emit facts about what happened; the platform decides what they mean |

> [!IMPORTANT]
> Games built with this SDK do **not** calculate scores, award points, or make decisions about user progress. They observe and report—the platform does the rest.

---

## 🏗️ Architecture Overview

```mermaid
flowchart TB
    subgraph Platform["☁️ PLATFORM (Trusted)"]
        SM[Session Management]
        SC[Score Calculation]
        RW[Rewards & Progression]
        AN[Analytics & Insights]
        DB[(User Data)]
    end
    
    subgraph SDK["📦 SDK (Boundary)"]
        VAL[Event Validation]
        CAP[Capability Guard]
        CTX[Context Provider]
    end
    
    subgraph Game["🎮 GAME (Untrusted)"]
        UI[Render UI]
        INP[Handle Input]
        EMT[Emit Events]
    end
    
    Game -->|"Events (facts)"| SDK
    SDK -->|"Validated events"| Platform
    Platform -->|"Context & State"| SDK
    SDK -->|"Props"| Game
```

---

## 🧭 Quick Navigation

### 🚀 Getting Started
| Page | Description |
|------|-------------|
| [[Getting Started]] | Installation, prerequisites, and your first game |
| [[Core Concepts]] | Philosophy, architecture, and trust model |

### 📚 Core Reference
| Page | Description |
|------|-------------|
| [[Type System]] | Branded types, validation, and type safety |
| [[Event System]] | Event categories, emission, and validation |
| [[Capabilities]] | Audio, haptics, sensors, and graceful degradation |
| [[State Management]] | Ephemeral vs. persistent state, migrations |
| [[Game Context]] | Lifecycle states: INITIAL → IN_SESSION → ENDED |

### 🛠️ Development
| Page | Description |
|------|-------------|
| [[Developer Tooling]] | Dev harness, event inspector, mock contexts |
| [[API Reference]] | Complete API documentation |
| [[Best Practices]] | Guidelines, patterns, and optimization tips |
| [[FAQ]] | Common questions and troubleshooting |

---

## 💡 Core Philosophy

> [!NOTE]
> **Games log observations—not conclusions.**

```diff
- ❌ "user improved"
- ❌ "this was hard"  
- ❌ "award 100 points"

+ ✅ what happened
+ ✅ when it happened
+ ✅ under what conditions
+ ✅ how long it took
```

The platform interprets these observations to calculate scores, detect patterns, and personalize the experience. This separation ensures consistency, prevents manipulation, and allows the platform to evolve without requiring game updates.

---

## ⚡ Quick Start

### Installation

```bash
npm install @secondsuntech/games-sdk
```

### Minimal Example

```typescript
import { createGame } from '@secondsuntech/games-sdk';
import type { GameRenderProps } from '@secondsuntech/games-sdk';

// 1️⃣ Define your game component
function MyGame({ context, emit }: GameRenderProps) {
  if (context.state !== 'IN_SESSION') {
    return <div>Waiting for session...</div>;
  }
  
  const handleAction = () => {
    emit({
      type: 'PERFORMANCE_REPORTED',
      accuracy: 1.0,
      reactionTimeMs: 250,
    });
  };
  
  return <button onClick={handleAction}>Play!</button>;
}

// 2️⃣ Register with the platform
export const game = createGame({
  metadata: {
    id: 'com.example.my-game',
    name: 'My Game',
    version: '1.0.0',
    categories: ['memory'],
    recommendedSessionDurationMs: 300000, // 5 minutes
    capabilities: [],
    stateSchemaVersion: 1,
  },
  capabilities: [],
  render: MyGame,
});
```

---

## 🔗 External Links

| Resource | Link |
|----------|------|
| 📦 GitHub Repository | [SecondSun-Technologies/games-sdk](https://github.com/SecondSun-Technologies/games-sdk) |
| 🐛 Issue Tracker | [Report bugs & request features](https://github.com/SecondSun-Technologies/games-sdk/issues) |
| 🌐 SecondSun Website | [secondsuntech.com](https://secondsuntech.com) |

---

<div align="center">

**Ready to build?** Start with [[Getting Started]] →

</div>
