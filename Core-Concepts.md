# 🧠 Core Concepts

Understanding the philosophy behind the Games SDK is essential for building effective cognitive wellness games.

---

## 🎯 The Fundamental Principle

> [!IMPORTANT]
> **Games are observers, not decision-makers.**
> 
> Your game watches what happens and reports it. The platform decides what those observations mean.

---

## 🏗️ Architecture Model

```mermaid
flowchart TB
    subgraph Platform["☁️ PLATFORM — The Authority"]
        direction TB
        P1["📊 Session Management"]
        P2["🏆 Score Calculation"]
        P3["🎁 Rewards & Progression"]
        P4["📈 Analytics & Insights"]
        P5["💾 User Data Storage"]
    end
    
    subgraph Boundary["📦 SDK — The Gatekeeper"]
        direction TB
        B1["✅ Event Validation"]
        B2["🔒 Capability Guard"]
        B3["📋 Context Provider"]
    end
    
    subgraph Game["🎮 GAME — The Reporter"]
        direction TB
        G1["🖼️ Render UI"]
        G2["👆 Handle Input"]
        G3["📤 Emit Observations"]
    end
    
    Game -->|"Events (facts only)"| Boundary
    Boundary -->|"Validated telemetry"| Platform
    Platform -->|"Context & permissions"| Boundary
    Boundary -->|"Props"| Game
    
    style Platform fill:#2d5a3d,stroke:#4ade80
    style Boundary fill:#4a4a6a,stroke:#a78bfa
    style Game fill:#5a3d3d,stroke:#f87171
```

---

## 🔑 Key Principles

### 1. 🔒 Games are Unprivileged

Games have **no direct access** to:

| ❌ Not Available | Why |
|------------------|-----|
| User data | Privacy and security |
| Persistent storage | Platform manages consistency |
| Network requests | Prevents data exfiltration |
| Scoring algorithms | Ensures fairness |
| Reward systems | Prevents manipulation |

> [!NOTE]
> Everything flows through the platform. This isn't a limitation—it's a feature that ensures consistency, security, and the ability to evolve the platform without breaking games.

---

### 2. 📊 Games Emit Facts, Not Decisions

This is the most important concept to internalize:

```typescript
// ❌ WRONG — These are conclusions, not observations
emit({ type: 'USER_IMPROVED', improvement: 15 });
emit({ type: 'AWARD_POINTS', points: 100 });
emit({ type: 'DIFFICULTY_WAS_TOO_HARD' });
emit({ type: 'SESSION_WAS_GOOD' });
```

```typescript
// ✅ CORRECT — Observable facts
emit({
  type: 'PERFORMANCE_REPORTED',
  accuracy: 0.85,           // What proportion were correct?
  reactionTimeMs: 342,      // How fast did they respond?
  errorCount: 3,            // How many mistakes?
  streakLength: 7,          // What was their best streak?
});
```

> [!TIP]
> **Ask yourself:** "Can I measure this objectively?" If the answer is yes, it's a fact. If it requires interpretation, let the platform handle it.

| Game Reports | Platform Decides |
|--------------|------------------|
| Accuracy was 85% | User is improving |
| Reaction time was 342ms | Difficulty should adjust |
| 3 errors were made | Points to award |
| Level took 45 seconds | Session quality rating |

---

### 3. 🕐 Platform Owns Session Lifecycle

```mermaid
stateDiagram-v2
    [*] --> INITIAL: Game loaded
    INITIAL --> IN_SESSION: Platform creates session
    IN_SESSION --> ENDED: Session completes
    ENDED --> INITIAL: Play again
    ENDED --> [*]: Exit game
    
    note right of INITIAL: Show start screen
    note right of IN_SESSION: Active gameplay
    note right of ENDED: Show results
```

```typescript
// The platform CREATES sessions
// Games ACKNOWLEDGE them

if (context.state === 'IN_SESSION') {
  // Now we can emit session events
  emit({
    type: 'SESSION_STARTED',
    sessionId: context.sessionId,
  });
}
```

> [!CAUTION]
> Games **cannot** start or end sessions. They can only report what happened during them.

---

### 4. 📋 Capabilities are Explicit

```typescript
// Step 1: Declare in metadata (compile-time contract)
metadata: {
  capabilities: ['audio', 'haptics'],
}

// Step 2: Request at runtime (may still be denied!)
const audio = getCapability('audio');

// Step 3: Always check before using
if (audio.isAvailable) {
  audio.api.playSound('success');
} else {
  console.log('Audio unavailable:', audio.unavailableReason);
  // Fall back to visual feedback
}
```

---

### 5. 🛡️ Graceful Degradation is Required

Capabilities can be denied for many reasons:

| Denial Reason | Example |
|---------------|---------|
| User preference | User muted the app |
| Device limitation | No vibration motor |
| Platform mode | "Quiet hours" active |
| System state | Battery saver enabled |
| Permission | User denied sensor access |

> [!WARNING]
> Your game **must** handle all these cases gracefully. Never assume a capability will be available.

```typescript
function onSuccess() {
  // 🔊 Try audio (may be denied)
  if (audio.isAvailable) {
    audio.api.playSound('success');
  }
  
  // 📳 Try haptics (may be denied)
  if (haptics.isAvailable) {
    haptics.api.trigger('success');
  }
  
  // ✅ Always show visual feedback (always works)
  showSuccessAnimation();
}
```

---

## 📜 The Event Contract

The `emit()` function has a strict, predictable contract:

| Property | Guarantee |
|----------|-----------|
| **Returns** | `void` (never a Promise) |
| **Throws** | Never |
| **Blocks** | Never |
| **Confirms** | Never (fire-and-forget) |

```typescript
emit(event);  // That's it. Move on.
// ❌ Don't await
// ❌ Don't check return value
// ❌ Don't wrap in try/catch
```

---

## ✅ Validation Philosophy

The SDK validates all events at the boundary:

| Environment | Invalid Event | Out-of-Range Value |
|-------------|---------------|-------------------|
| **Development** | 🔴 Console error + drop | 🟡 Console warn + clamp |
| **Production** | Silent drop | Silent clamp |

> [!TIP]
> In development, the SDK is **loud** so you catch bugs early. In production, it's **silent** so users aren't affected by edge cases.

```typescript
// Example: accuracy slightly over 1.0
emit({ type: 'PERFORMANCE_REPORTED', accuracy: 1.00001 });

// Development: Warning logged, value clamped to 1.0, event sent
// Production: Value silently clamped to 1.0, event sent
```

---

## 🔐 Trust Model

```mermaid
flowchart LR
    subgraph Untrusted["🔓 Untrusted Zone"]
        GAME["🎮 Game Code"]
    end
    
    subgraph Boundary["🛡️ Trust Boundary"]
        SDK["📦 SDK"]
    end
    
    subgraph Trusted["🔒 Trusted Zone"]
        PLATFORM["☁️ Platform"]
    end
    
    GAME -->|"Raw events"| SDK
    SDK -->|"Validated events"| PLATFORM
    
    SDK -.->|"Clamp/drop invalid"| SDK
    
    style Untrusted fill:#5a3d3d,stroke:#f87171
    style Boundary fill:#4a4a6a,stroke:#a78bfa
    style Trusted fill:#2d5a3d,stroke:#4ade80
```

The SDK treats game code as **untrusted input**:

- ✅ All events are validated at the boundary
- ✅ Invalid data is clamped or dropped
- ✅ Errors never propagate to the platform
- ✅ Games cannot crash the platform

---

## ⏭️ Next Steps

| Topic | Description |
|-------|-------------|
| [[Type System]] | Branded types and compile-time safety |
| [[Event System]] | Complete event reference |
| [[Game Context]] | Lifecycle states and context data |
