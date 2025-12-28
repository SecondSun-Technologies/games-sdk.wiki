# ⚙️ Capabilities

Capabilities are explicit requests for platform features. They represent a **permission model** where games must declare what they need, and the platform decides whether to grant access.

---

## 🎯 Philosophy

```typescript
// Declaration is a REQUEST, not a GRANT
metadata: {
  capabilities: ['audio', 'haptics'],  // "I would like these"
}

// Platform may still deny at runtime
const audio = getCapability('audio');
if (!audio.isAvailable) {
  // User disabled, device unsupported, quiet mode, etc.
  console.log(audio.unavailableReason);
}
```

> [!IMPORTANT]
> **Graceful degradation is required, not optional.** Your game must work (perhaps with reduced functionality) even when capabilities are denied.

---

## 🔄 Capability Flow

```mermaid
flowchart TD
    A["📝 Declare in metadata"] --> B{"🔍 Request at runtime"}
    B --> C{"✅ Available?"}
    C -->|Yes| D["🎯 Use the API"]
    C -->|No| E["📋 Check unavailableReason"]
    E --> F["🔄 Graceful fallback"]
    
    style D fill:#2d5a3d,stroke:#4ade80
    style F fill:#4a4a6a,stroke:#a78bfa
```

---

## 📋 Available Capabilities

| Capability | Icon | Description |
|------------|------|-------------|
| `audio` | 🔊 | Sound effects and audio playback |
| `haptics` | 📳 | Vibration feedback |
| `timers` | ⏱️ | High-precision timing |
| `sensors` | 📡 | Device motion sensors |
| `animations` | 🎬 | Guaranteed animation frames |

---

## 🔊 Audio

Sound effects and audio playback.

```typescript
const audio = getCapability('audio');

if (audio.isAvailable) {
  // Play a sound
  audio.api.playSound('success', { 
    volume: 0.8, 
    loop: false 
  });
  
  // Stop a specific sound
  audio.api.stopSound('background');
  
  // Stop all sounds
  audio.api.stopAllSounds();
}
```

> [!NOTE]
> **May be denied if:**
> - User muted the app
> - Device is in silent mode
> - Platform is in quiet hours

---

## 📳 Haptics

Vibration feedback patterns.

```typescript
const haptics = getCapability('haptics');

if (haptics.isAvailable) {
  haptics.api.trigger('success');
}
```

| Pattern | Use Case |
|---------|----------|
| `light` | Subtle confirmation |
| `medium` | Standard feedback |
| `heavy` | Strong emphasis |
| `success` | Positive outcome |
| `error` | Mistake notification |
| `selection` | UI selection |

> [!NOTE]
> **May be denied if:**
> - User disabled haptics
> - Device doesn't support vibration
> - Battery saver is active

---

## ⏱️ Timers

High-precision timing for gameplay.

```typescript
const timers = getCapability('timers');

if (timers.isAvailable) {
  // Get precise current time
  const now = timers.api.now();  // Sub-millisecond precision
  
  // Schedule a callback
  const id = timers.api.setTimeout(() => {
    console.log('Timer fired!');
  }, 1000);
  
  // Cancel if needed
  timers.api.clearTimeout(id);
}
```

> [!NOTE]
> **May be denied if:**
> - Low power mode is active
> - Platform is restricting CPU usage

---

## 📡 Sensors

Device motion sensors (accelerometer, gyroscope).

```typescript
const sensors = getCapability('sensors');

if (sensors.isAvailable) {
  // Subscribe to accelerometer data
  const unsubscribe = sensors.api.onAccelerometer((data) => {
    console.log(`X: ${data.x}, Y: ${data.y}, Z: ${data.z}`);
    console.log(`Timestamp: ${data.timestamp}`);
  });
  
  // Clean up when done
  unsubscribe();
}
```

> [!CAUTION]
> Sensor callbacks may be **throttled or sampled** by the platform to conserve battery.

> [!NOTE]
> **May be denied if:**
> - User denied sensor permission
> - Device doesn't have sensors
> - Privacy mode is active

---

## 🎬 Animations

Guaranteed animation frames for smooth visuals.

```typescript
const animations = getCapability('animations');

if (animations.isAvailable) {
  const frameId = animations.api.requestAnimationFrame((timestamp) => {
    // Draw frame at timestamp
    renderGame(timestamp);
  });
  
  // Cancel if needed
  animations.api.cancelAnimationFrame(frameId);
}
```

> [!NOTE]
> **May be denied if:**
> - Low-end device with limited GPU
> - Battery saver is active
> - App is in background tab

---

## 🔧 Usage Pattern

```typescript
import { createCapabilityGuard } from '@secondsuntech/games-sdk';

// Create guard with declared capabilities
const { getCapability } = createCapabilityGuard({
  declaredCapabilities: metadata.capabilities,
  apiFactory: platformApiFactory,      // Provided by platform
  noOpApiFactory: platformNoOpFactory, // Provided by platform
});

// Request capability
const haptics = getCapability('haptics');

// ALWAYS check availability
if (haptics.isAvailable) {
  haptics.api.trigger('success');
} else {
  // Optional: log why it's unavailable
  console.log('Haptics unavailable:', haptics.unavailableReason);
  
  // Always have a visual fallback
  showSuccessAnimation();
}
```

---

## 📦 CapabilityResult

```typescript
interface CapabilityResult<TApi> {
  readonly isAvailable: boolean;
  readonly api: TApi;                   // No-op if unavailable
  readonly unavailableReason?: string;  // Only if unavailable
}
```

> [!TIP]
> If `isAvailable` is `false`, the `api` is a **no-op wrapper**—calling methods does nothing but won't throw errors. This makes it safe to call `.api` methods without checking, but you should still check for proper UX.

---

## ❌ Error Types

### CapabilityNotDeclaredError

Thrown when requesting an undeclared capability.

```typescript
// Metadata declares: ['audio']
getCapability('haptics');  // ❌ Throws CapabilityNotDeclaredError
```

> [!CAUTION]
> This is a **bug in your game**. Add the capability to your metadata.

### CapabilityDeniedError

> [!WARNING]
> **This error should never be caught.** If you're catching it, your code is wrong.

Check `isAvailable` instead:

```typescript
// ❌ Wrong pattern
try {
  haptics.api.trigger('success');
} catch (e) {
  if (e instanceof CapabilityDeniedError) { ... }
}

// ✅ Correct pattern
if (haptics.isAvailable) {
  haptics.api.trigger('success');
}
```

---

## ✅ Best Practices

### 1. Always Check Availability

```typescript
// ✅ Good
if (audio.isAvailable) {
  audio.api.playSound('click');
}

// ❌ Bad — assumes availability
audio.api.playSound('click');
```

### 2. Provide Visual Alternatives

```typescript
function confirmAction() {
  // Try non-visual feedback
  if (haptics.isAvailable) {
    haptics.api.trigger('success');
  }
  
  // ALWAYS show visual feedback too
  showSuccessAnimation();  // ← This always works
}
```

### 3. Declare Only What You Need

```typescript
// ❌ Don't hoard capabilities
capabilities: ['audio', 'haptics', 'sensors', 'animations', 'timers']

// ✅ Be specific about what you actually use
capabilities: ['audio', 'haptics']
```

> [!TIP]
> Unused capability declarations waste resources and may trigger unnecessary permission prompts.

---

## ⏭️ Next Steps

| Topic | Description |
|-------|-------------|
| [[State Management]] | Ephemeral and persistent state |
| [[Developer Tooling]] | Testing capabilities locally |
| [[API Reference]] | Complete capability API docs |
