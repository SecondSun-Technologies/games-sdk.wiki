# 🛠️ Developer Tooling

Tools for developing and testing games locally without the platform.

---

## 📋 Overview

| Tool | Purpose |
|------|---------|
| **[[Simulator]]** | Interactive device simulator for visual testing |
| **Dev Harness** | Complete local testing environment |
| **Event Inspector** | Capture and analyze emitted events |
| **Mock Contexts** | Generate context objects for testing |
| **Mock Capability APIs** | Test capability behavior locally |

> [!TIP]
> For visual testing across device profiles, use the [[Simulator]]. For programmatic testing and CI, use the Dev Harness below.

---

## 🎯 Dev Harness

The dev harness provides a complete local testing environment that simulates the platform.

```typescript
import { createDevHarness } from '@secondsuntech/games-sdk/dev';

const harness = createDevHarness({
  metadata: myGameMetadata,
  logEvents: true,  // Log all events to console
  contextOptions: {
    savedGameState: { highScore: 100 },
  },
});

// Use in your app
<MyGame 
  context={harness.context} 
  emit={harness.emit} 
/>
```

### Harness API

```typescript
interface DevHarness {
  // Core
  context: GameContext;                     // Current context
  emit: (event: GameEvent) => void;         // Event emitter
  capabilities: CapabilityGuard;            // Capability guard
  inspector: EventInspector;                // Event inspector
  
  // State management
  setContextState(state): void;             // Switch context state
  updateContext(options): void;             // Update context options
  getSessionId(): SessionId | undefined;    // Current session
  reset(): void;                            // Reset to initial state
}
```

### Switching Context States

Test different lifecycle states:

```typescript
// Pre-session state
harness.setContextState('INITIAL');

// Active gameplay
harness.setContextState('IN_SESSION');

// Post-session state
harness.setContextState('ENDED');
```

### Updating Context

```typescript
// Update context with new options
harness.updateContext({
  savedGameState: { level: 5, highScore: 1000 },
  accessibilityPrefs: { reduceMotion: true, highContrast: true },
});
```

---

## 🔍 Event Inspector

Capture and inspect emitted events for testing and debugging.

```typescript
import { createEventInspector } from '@secondsuntech/games-sdk/dev';

const inspector = createEventInspector();

// Capture events
inspector.capture(emittedEvent);

// Get all events
const history = inspector.getHistory();

// Filter by type
const performanceEvents = inspector.filterByType('PERFORMANCE_REPORTED');

// Get statistics
const stats = inspector.getStats();
console.log(stats.totalEvents);
console.log(stats.byType['PERFORMANCE_REPORTED']);

// Clear history
inspector.clear();

// Export as JSON
const json = inspector.toJSON();
```

### Inspector API

```typescript
interface EventInspector {
  capture(event: EmittedEvent): void;
  getHistory(): readonly EmittedEvent[];
  filterByType(type: string): readonly EmittedEvent[];
  getStats(): EventStats;
  clear(): void;
  toJSON(): string;
  subscribe(handler): () => void;
}
```

> [!TIP]
> Use `subscribe()` to react to events in real-time for live debugging.

---

## 🎭 Mock Contexts

Generate mock context objects for testing.

```typescript
import {
  createMockInitialContext,
  createMockInSessionContext,
  createMockSessionEndedContext,
  createMockContext,
} from '@secondsuntech/games-sdk/dev';

// Pre-session context
const initial = createMockInitialContext(metadata);

// Active session with options
const inSession = createMockInSessionContext(metadata, {
  savedGameState: { level: 5 },
  progression: { currentLevel: 10, sessionsPlayed: 5 },
  accessibilityPrefs: { reduceMotion: true },
});

// Post-session context
const ended = createMockSessionEndedContext(metadata, {
  sessionSummary: { 
    levelsCompleted: 3,
    finalAccuracy: 0.85,
  },
});

// Generic helper
const ctx = createMockContext('IN_SESSION', metadata, options);
```

### Default Values

```typescript
import {
  DEFAULT_ACCESSIBILITY_PREFS,
  MAX_ACCESSIBILITY_PREFS,
  DEFAULT_ORG_CONFIG,
  DEFAULT_PROGRESSION,
  EXPERIENCED_PROGRESSION,
} from '@secondsuntech/games-sdk/dev';

// Test with maximum accessibility settings
const context = createMockInSessionContext(metadata, {
  accessibilityPrefs: MAX_ACCESSIBILITY_PREFS,
});

// Test with experienced user progression
const context = createMockInSessionContext(metadata, {
  progression: EXPERIENCED_PROGRESSION,
});
```

---

## 🔊 Mock Capability APIs

Development implementations that log to console.

```typescript
import {
  createMockCapabilityApi,
  createNoOpCapabilityApi,
} from '@secondsuntech/games-sdk/dev';

// Create capability guard with mock APIs
const { getCapability } = createCapabilityGuard({
  declaredCapabilities: ['audio', 'haptics'],
  apiFactory: createMockCapabilityApi,
  noOpApiFactory: createNoOpCapabilityApi,
});

// Now capability calls log to console
const audio = getCapability('audio');
audio.api.playSound('click');
// Console: [Audio] Play: click { volume: 1, loop: false }
```

---

## 📦 Import Paths

> [!IMPORTANT]
> Dev tools are on a separate import path and are **tree-shaken in production builds**.

```typescript
// Main SDK (included in production)
import { createGame } from '@secondsuntech/games-sdk';

// Dev tools (excluded from production)
import { createDevHarness } from '@secondsuntech/games-sdk/dev';
```

---

## 🧪 Testing Setup

### Example Test with Jest/Vitest

```typescript
import { createDevHarness } from '@secondsuntech/games-sdk/dev';
import { render, screen, fireEvent } from '@testing-library/react';
import MyGame from './MyGame';
import { game } from './index';

describe('MyGame', () => {
  let harness: ReturnType<typeof createDevHarness>;
  
  beforeEach(() => {
    harness = createDevHarness({
      metadata: game.metadata,
      logEvents: false,  // Quiet in tests
    });
    harness.setContextState('IN_SESSION');
  });
  
  afterEach(() => {
    harness.reset();
  });
  
  it('emits PERFORMANCE_REPORTED on button click', () => {
    render(
      <MyGame 
        context={harness.context} 
        emit={harness.emit} 
      />
    );
    
    fireEvent.click(screen.getByText('Complete Level'));
    
    const events = harness.inspector.getHistory();
    expect(events).toHaveLength(1);
    expect(events[0].event.type).toBe('PERFORMANCE_REPORTED');
  });
  
  it('handles all context states', () => {
    // Test INITIAL
    harness.setContextState('INITIAL');
    const { rerender } = render(
      <MyGame context={harness.context} emit={harness.emit} />
    );
    expect(screen.getByText('Start')).toBeInTheDocument();
    
    // Test IN_SESSION
    harness.setContextState('IN_SESSION');
    rerender(<MyGame context={harness.context} emit={harness.emit} />);
    expect(screen.getByText('Playing')).toBeInTheDocument();
    
    // Test ENDED
    harness.setContextState('ENDED');
    rerender(<MyGame context={harness.context} emit={harness.emit} />);
    expect(screen.getByText('Results')).toBeInTheDocument();
  });
});
```

---

## 📚 Storybook Integration

```typescript
// MyGame.stories.tsx
import { createDevHarness } from '@secondsuntech/games-sdk/dev';
import MyGame from './MyGame';
import { game } from './index';

export default {
  title: 'Games/MyGame',
  component: MyGame,
};

// Base harness
const createHarness = () => createDevHarness({ metadata: game.metadata });

// Default story
export const Default = () => {
  const harness = createHarness();
  harness.setContextState('IN_SESSION');
  return <MyGame context={harness.context} emit={harness.emit} />;
};

// Accessibility variants
export const ReducedMotion = () => {
  const harness = createHarness();
  harness.setContextState('IN_SESSION');
  harness.updateContext({
    accessibilityPrefs: { reduceMotion: true },
  });
  return <MyGame context={harness.context} emit={harness.emit} />;
};

export const HighContrast = () => {
  const harness = createHarness();
  harness.setContextState('IN_SESSION');
  harness.updateContext({
    accessibilityPrefs: { highContrast: true },
  });
  return <MyGame context={harness.context} emit={harness.emit} />;
};

// Dark mode
export const DarkMode = () => {
  const harness = createHarness();
  harness.setContextState('IN_SESSION');
  harness.updateContext({ themeMode: 'dark' });
  return <MyGame context={harness.context} emit={harness.emit} />;
};
```

---

## ⏭️ Next Steps

| Topic | Description |
|-------|-------------|
| [[Best Practices]] | Testing patterns and guidelines |
| [[API Reference]] | Complete API documentation |
| [[FAQ]] | Common questions |
