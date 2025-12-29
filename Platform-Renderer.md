# Platform Renderer

The single entry point for rendering games. Games never bootstrap themselves.

## The Golden Rule

> **No `ReactDOM.createRoot` in games. Ever.**
> 
> No `AppRegistry` either. Games don't know what platform they're on.

---

## Web Rendering: renderGame()

```typescript
import { renderGame } from '@secondsuntech/games-sdk/platform';

// Platform code (NOT game code)
const handle = await renderGame(game, document.getElementById('root')!, {
  context: initialContext,
  emit: platformEmitHandler,
  themeMode: 'dark',
  accessibility: userPrefs.accessibility,
});

// Later: update context
handle.updateContext(newContext);

// Later: update accessibility
handle.updateAccessibility(newPrefs);

// Later: unmount
handle.unmount();
```

### Parameters

```typescript
function renderGame<TState>(
  game: GameRegistration<TState>,
  mountPoint: Element | undefined,  // Required for web
  config: PlatformConfig
): Promise<RenderHandle>;
```

### PlatformConfig

```typescript
interface PlatformConfig {
  themeMode?: 'light' | 'dark';      // Theme mode
  theme?: Theme;                      // Custom theme (overrides themeMode)
  accessibility?: AccessibilityPrefs; // Accessibility preferences
  context: GameContext;               // Initial game context
  emit: (event: unknown) => void;     // Event emitter
}
```

### RenderHandle

```typescript
interface RenderHandle {
  updateContext(context: GameContext): void;
  updateAccessibility(prefs: AccessibilityPrefs): void;
  unmount(): void;
}
```

---

## React Native Rendering: renderGameNative()

For React Native apps, the SDK provides `renderGameNative()` which returns a component for embedding.

> [!IMPORTANT]
> The native renderer does **NOT** use `AppRegistry.registerComponent`. Host apps mount `GameRoot` in their own navigation structure.

```typescript
import { renderGameNative } from '@secondsuntech/games-sdk/platform';

// Host app code (NOT game code)
const { GameRoot, sessionDriver, updateAccessibility } = renderGameNative(
  game,
  runtime,
  {
    orgConfig: { orgName: 'Acme', enableCompetitiveFeatures: true },
    progression: userProgression,
    onEvent: (event) => sendToBackend(event),
  }
);

// Mount in your navigation
function GameScreen() {
  return <GameRoot />;
}

// Start session when ready
sessionDriver.startSession(sessionId);

// Update accessibility if user changes settings
updateAccessibility(newPrefs);
```

### NativeRenderResult

```typescript
interface NativeRenderResult {
  /** React component to mount in host app's navigation */
  readonly GameRoot: ComponentType;
  
  /** Session driver for lifecycle control */
  readonly sessionDriver: SessionDriver;
  
  /** Update accessibility preferences */
  readonly updateAccessibility: (prefs: AccessibilityPrefs) => void;
}
```

---

## What Renderers Do

1. **Detects environment** - Web vs React Native
2. **Creates appropriate root** - ReactDOM.createRoot (web) or component (native)
3. **Injects ThemeProvider** - With tokens and accessibility
4. **Passes context and emit** - To game component
5. **Hides all environment details** - Games never see them

---

## createGameElement()

For testing or embedding in existing React apps:

```typescript
import { createGameElement } from '@secondsuntech/games-sdk/platform';

const element = createGameElement(game, {
  context: mockContext,
  emit: mockEmit,
  themeMode: 'light',
});

// Use in tests
render(element);
```

---

## Environment Detection

Games should not be aware of their environment:

```typescript
// ❌ Wrong - game checking platform
if (Platform.OS === 'ios') {
  // do something
}

// ✅ Right - game just renders
<View padding="md">
  <Text>Works everywhere</Text>
</View>
```

If a game ever says "on mobile we do X", something went wrong.

---

## Package Exports

The SDK uses conditional exports for platform resolution:

| Import | Web | React Native |
|--------|-----|--------------|
| `@secondsuntech/games-sdk/platform` | `renderGame()` | `renderGameNative()` |
| `@secondsuntech/games-sdk/ui` | Web primitives (div, span) | Native primitives (RN View, Text) |

Metro bundler automatically resolves the correct files.

---

## Next Steps

- [[UI Primitives]] - What games render with
- [[Theme System]] - How theming works
- [[Game Context]] - Lifecycle states

