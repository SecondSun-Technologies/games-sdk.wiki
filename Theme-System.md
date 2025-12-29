# Theme System

The SDK owns the design system. Games consume tokens, they don't define them.

## Token Types

### Colors

```typescript
interface ColorTokens {
  background: string;   // Primary background
  surface: string;      // Elevated surfaces (cards, modals)
  primary: string;      // Brand/action color
  textPrimary: string;  // Primary text
  textSecondary: string; // Muted text
  danger: string;       // Error/danger
  success: string;      // Success
  warning: string;      // Warning
  border: string;       // Borders/dividers
}
```

### Spacing

```typescript
interface SpacingTokens {
  xs: number;  // 4px
  sm: number;  // 8px
  md: number;  // 16px
  lg: number;  // 24px
  xl: number;  // 32px
  xxl: number; // 48px
}
```

### Typography

Base font sizes (multiplied by `fontScale` for accessibility):

```typescript
interface TypographyTokens {
  caption: number;  // 12px base
  body: number;     // 16px base
  heading: number;  // 24px base
  title: number;    // 32px base
}
```

### Radius

```typescript
interface RadiusTokens {
  sm: number;   // 4px
  md: number;   // 8px
  lg: number;   // 16px
  full: number; // 9999px (pill)
}
```

---

## Using Tokens

Tokens are accessed via semantic prop names, not values:

```typescript
// ✅ Correct - semantic token names
<View padding="md" background="surface" radius="lg">
  <Text size="heading" color="primary">Hello</Text>
</View>

// ❌ Wrong - arbitrary values
<View style={{ padding: 16, backgroundColor: '#6366F1' }}>
```

---

## Themes

The SDK provides light and dark themes:

```typescript
import { LIGHT_THEME, DARK_THEME, getDefaultTheme } from '@secondsuntech/games-sdk/theme';

// Platform chooses theme based on user preference
const theme = getDefaultTheme(userPreference.themeMode);
```

### Light Theme Colors

| Token | Value |
|-------|-------|
| background | `#FFFFFF` |
| surface | `#F5F5F5` |
| primary | `#6366F1` |
| textPrimary | `#1F2937` |
| textSecondary | `#6B7280` |
| danger | `#EF4444` |
| success | `#10B981` |

### Dark Theme Colors

| Token | Value |
|-------|-------|
| background | `#111827` |
| surface | `#1F2937` |
| primary | `#818CF8` |
| textPrimary | `#F9FAFB` |
| textSecondary | `#9CA3AF` |
| danger | `#F87171` |
| success | `#34D399` |

---

## Accessibility Integration

The theme context automatically includes accessibility preferences:

```typescript
interface ThemeContextValue {
  tokens: ThemeTokens;
  mode: 'light' | 'dark';
  accessibility: AccessibilityPrefs;
  
  // Computed helpers
  color(token: ColorToken): string;
  spacing(token: SpacingToken): number;
  fontSize(token: TypographyToken): number;  // Scaled by fontScale
  radius(token: RadiusToken): number;
  minHitTarget: number;  // Scaled by largerTouchTargets
  reduceMotion: boolean;
}
```

**All primitives use these automatically.** Games never compute font sizes or hit targets manually.

---

## ThemeProvider

Injected by the platform renderer. Games never use this directly.

```typescript
import { ThemeProvider } from '@secondsuntech/games-sdk/theme';

// Platform code only
<ThemeProvider theme={theme} accessibility={prefs}>
  <GameComponent />
</ThemeProvider>
```

---

## Next Steps

- [[UI Primitives]] - Using primitives with tokens
- [[Platform Renderer]] - How games are rendered
