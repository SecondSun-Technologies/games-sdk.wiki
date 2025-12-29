# 🖥️ Device Simulator

The SecondSun Games SDK includes a standalone device simulator for testing games locally across different device profiles, accessibility settings, and platform capabilities.

---

## 📋 Overview

| Feature | Description |
|---------|-------------|
| **Device Profiles** | Switch between iPhone, Android, iPad, and web viewports |
| **Theme Mode** | Toggle between light and dark themes |
| **Accessibility Testing** | Enable/disable accessibility features in real-time |
| **Capability Control** | Enable/disable audio, haptics, sensors, etc. |
| **Event Inspector** | Monitor all game events in real-time |
| **Session Management** | Start, complete, or exit game sessions |

> [!TIP]
> The simulator is separate from the programmatic Dev Harness (covered in [[Developer Tooling]]). Use the simulator for visual testing and the Dev Harness for unit tests.

---

## 🚀 Getting Started

### Running the Simulator

From the monorepo root:

```bash
# Navigate to simulator package
cd packages/games-sdk-simulator

# Install dependencies
npm install

# Start the development server
npm run dev
```

The simulator will open at `http://localhost:5173` (Vite default).

### Loading a Game

Games are loaded via the browser console using the global `simulatorLoadGame` function:

```javascript
// In browser console
window.simulatorLoadGame(myGameRegistration);
```

#### Example: Loading from a Game Project

If you're developing a game locally:

```javascript
// In your game's entry file
import { game } from './index';

// Expose for simulator loading (dev only)
if (typeof window !== 'undefined') {
  window.myGame = game;
}
```

Then in the simulator console:

```javascript
window.simulatorLoadGame(window.myGame);
```

---

## 🖼️ Simulator Interface

The simulator has a **three-panel layout**:

```
┌─────────────────────────────────────────────────────────────────┐
│  Control Panel  │       Device Frame       │   Event Inspector  │
│                 │                          │                    │
│  • Device       │    ┌──────────────┐      │   Events (0)       │
│  • Theme        │    │              │      │                    │
│  • Accessibility│    │    Game      │      │   No events yet    │
│  • Capabilities │    │   Viewport   │      │                    │
│                 │    │              │      │                    │
│                 │    └──────────────┘      │                    │
│                 │                          │                    │
│                 │  ▶️ Start Session        │                    │
└─────────────────────────────────────────────────────────────────┘
```

| Panel | Purpose |
|-------|---------|
| **Control Panel** (left) | Configure device profile and runtime settings |
| **Device Frame** (center) | Displays game in a scaled device viewport |
| **Event Inspector** (right) | Shows all emitted game events with timestamps |

---

## 📱 Device Profiles

The simulator includes **5 pre-configured device profiles**:

| Device | Platform | Viewport | Pixel Ratio | Safe Area |
|--------|----------|----------|-------------|-----------|
| **iPhone 14 Pro** | iOS | 393 × 852 | 3x | Top: 59, Bottom: 34 |
| **iPhone SE** | iOS | 375 × 667 | 2x | Top: 20 |
| **Pixel 7** | Android | 412 × 915 | 2.625x | Top: 24 |
| **iPad Mini** | iOS | 744 × 1133 | 2x | Top: 24, Bottom: 20 |
| **Web Browser** | Web | 390 × 700 | 2x | None |

### Profile Defaults

Each profile includes sensible defaults:

```typescript
{
  themeMode: 'dark' | 'light',
  accessibilityPrefs: {
    reduceMotion: false,
    highContrast: false,
    fontScale: 1.0,
    screenReaderActive: false,
    largerTouchTargets: false,
    colorBlindMode: 'none',
  },
  capabilities: {
    audio: true,
    haptics: true,
    timers: true,
    sensors: true,
    animations: true,
  },
}
```

> [!NOTE]
> When switching device profiles, all override settings reset to the new profile's defaults.

---

## 🎨 Theme Mode

Toggle between **Light** (☀️) and **Dark** (🌙) themes:

- Games receive the theme via `context.runtime.themeMode`
- Changes apply instantly without reloading
- Test theme-responsive designs without device settings changes

---

## ♿ Accessibility Settings

Test accessibility features in real-time:

| Setting | Description | Use Case |
|---------|-------------|----------|
| **Reduce Motion** | Disables non-essential animations | Motion sensitivity |
| **High Contrast** | Enhances color contrast | Vision impairment |
| **Larger Touch Targets** | Increases button sizes | Motor impairment |
| **Screen Reader** | Simulates screen reader active | Blind users |
| **Font Scale** | Slider from 0.8× to 2.0× | Vision impairment |

### Testing Checklist

Games should gracefully handle:

- [ ] All animations respect `reduceMotion`
- [ ] UI is readable at `fontScale: 2.0`
- [ ] Interactive elements work with `largerTouchTargets`
- [ ] Content is understandable without color alone
- [ ] All interactive elements have accessible labels

---

## 🔧 Capability Toggles

Enable or disable platform capabilities to test graceful degradation:

| Capability | Description |
|------------|-------------|
| **Audio** | Sound effects and music playback |
| **Haptics** | Vibration feedback |
| **Timers** | Time-based game mechanics |
| **Sensors** | Device sensors (accelerometer, etc.) |
| **Animations** | Animation frame requests |

### Testing Capability Degradation

When a capability is disabled:

```typescript
// Game code
const audio = capabilities.getCapability('audio');

if (audio.hasPermission) {
  audio.api.playSound('success');
} else {
  // Fallback: visual feedback only
  console.log('Audio unavailable:', audio.reason);
}
```

> [!IMPORTANT]
> Always provide fallbacks when capabilities are unavailable. The simulator helps verify your fallback behavior works correctly.

---

## 🎮 Session Controls

Manage game session lifecycle:

### Session States

```mermaid
stateDiagram-v2
    [*] --> INITIAL: Load Game
    INITIAL --> IN_SESSION: Start Session
    IN_SESSION --> ENDED: Complete/Exit
    ENDED --> INITIAL: Reset
```

### Session Actions

| Button | Action | End Reason |
|--------|--------|------------|
| **▶️ Start Session** | Begins a new game session | — |
| **✓ Complete** | Ends session normally | `completed` |
| **✕ Exit** | User exits early | `user_exit` |

### Auto-Start Behavior

The simulator **automatically starts a session** when a game is loaded. This mirrors the platform behavior where games are launched into active sessions.

---

## 🔍 Event Inspector

The Event Inspector panel displays all game events in real-time:

### Event Entry Format

```
┌─────────────────────────────────────────┐
│ PERFORMANCE_REPORTED      3:42:15 PM    │
├─────────────────────────────────────────┤
│ {                                       │
│   "type": "PERFORMANCE_REPORTED",       │
│   "accuracy": 1.0,                      │
│   "reactionTimeMs": 250                 │
│ }                                       │
└─────────────────────────────────────────┘
```

### Features

| Feature | Description |
|---------|-------------|
| **Event Count** | Total events emitted shown in header |
| **Timestamps** | Each event shows when it was emitted |
| **JSON View** | Full event payload displayed as formatted JSON |
| **Clear Button** | Reset event history |

### Using for Debugging

1. **Verify event types**: Ensure correct event types are emitted
2. **Check payloads**: Validate event data structure
3. **Monitor timing**: Track when events fire during gameplay
4. **Test edge cases**: Verify events emit under all conditions

---

## 🏗️ Architecture

### How the Simulator Works

```mermaid
flowchart TB
    subgraph Simulator
        CP[Control Panel]
        RB[Runtime Builder]
        GF[Device Frame]
        EI[Event Inspector]
    end
    
    subgraph Loaded Game
        GR[GameRegistration]
    end
    
    CP --> |Settings| RB
    RB --> |PlatformRuntime| GF
    GR --> |renderGame| GF
    GF --> |Events| EI
```

### Runtime Builder

The simulator constructs a `PlatformRuntime` from device profile + UI overrides:

```typescript
interface PlatformRuntime {
  platform: 'ios' | 'android' | 'web';
  viewport: { width: number; height: number; pixelRatio: number };
  safeAreaInsets: { top: number; right: number; bottom: number; left: number };
  accessibilityPrefs: AccessibilityPrefs;
  themeMode: 'light' | 'dark';
  checkRuntimePermission: (capability: Capability) => PermissionResult;
  nowMs: () => number;
  log: (level: string, msg: string, data?: unknown) => void;
}
```

### Game Loading Flow

```typescript
// 1. Game is loaded via window global
window.simulatorLoadGame(game);

// 2. DeviceFrame detects loaded game
const game = getLoadedGame();

// 3. Game is rendered with platform runtime
const handle = await renderGame(game, mountPoint, runtime, options);

// 4. Session auto-starts
handle.sessionDriver.startSession(sessionId);
```

---

## 🧪 Integration with Dev Harness

The simulator and [[Developer Tooling|Dev Harness]] serve different purposes:

| Aspect | Simulator | Dev Harness |
|--------|-----------|-------------|
| **Purpose** | Visual testing | Unit/integration testing |
| **UI** | Full browser app | Programmatic API |
| **Device Simulation** | Yes, with frames | Mock context objects |
| **Real Rendering** | Yes | Component testing |
| **CI Integration** | Not suitable | Yes |

### Recommended Workflow

1. **Development**: Use simulator for visual iteration
2. **Testing**: Write tests with Dev Harness
3. **Pre-release**: Final visual check in simulator
4. **CI**: Run Dev Harness tests automatically

---

## 💡 Tips & Best Practices

### 1. Test All Device Profiles

Run through each profile to ensure your game:
- Handles different aspect ratios
- Respects safe area insets
- Works at different pixel ratios

### 2. Accessibility Testing Routine

```
1. Enable reduceMotion → Verify all animations pause
2. Set fontScale to 2.0 → Verify text is legible
3. Enable highContrast → Verify UI is visible
4. Enable largerTouchTargets → Verify buttons are tappable
```

### 3. Stress Test Events

Click rapidly to ensure:
- Events don't duplicate incorrectly
- Timestamps are accurate
- No events are lost

### 4. Test Session Lifecycle

```
1. Start session → Verify IN_SESSION state
2. Complete session → Verify ENDED state
3. Start new session → Verify clean state reset
```

---

## 🔧 Troubleshooting

### "No game loaded" Message

**Cause**: No game has been loaded via `simulatorLoadGame`.

**Solution**:
```javascript
// Ensure your game exports a GameRegistration
import { game } from './path/to/game';
window.simulatorLoadGame(game);
```

### Events Not Appearing

**Possible causes**:
1. Game is not calling `emit()`
2. Event validation is failing
3. Session is not active

**Debug steps**:
1. Check browser console for errors
2. Verify session is in `IN_SESSION` state
3. Add temporary `console.log` before `emit()` calls

### Capability Shows as Denied

**Cause**: Capability is unchecked in Control Panel.

**Solution**: Enable the capability toggle in the Control Panel.

---

## 📦 Package Structure

```
packages/games-sdk-simulator/
├── src/
│   ├── App.tsx              # Main app with 3-panel layout
│   ├── deviceProfiles.ts    # Device profile definitions
│   ├── gameLoader.ts        # Game loading API
│   ├── runtimeBuilder.ts    # PlatformRuntime construction
│   └── components/
│       ├── ControlPanel.tsx     # Left panel settings
│       ├── DeviceFrame.tsx      # Center device viewport
│       ├── EventInspector.tsx   # Right event log
│       └── SessionControls.tsx  # Session start/end buttons
├── index.html
├── package.json
└── vite.config.ts
```

---

## ⏭️ Next Steps

| Topic | Description |
|-------|-------------|
| [[Developer Tooling]] | Programmatic Dev Harness for testing |
| [[Event System]] | Understanding game events |
| [[Capabilities]] | Working with platform capabilities |
| [[Game Context]] | Lifecycle states and context |
