# UI Primitives

The SDK provides a constrained, opinionated UI rendering layer. Games render ONLY using these primitives.

## Critical Rules

### 1. Primitives are Stateless and Dumb
> **UI primitives are stateless render components. All game state lives in game code.**

Primitives:
- Do NOT manage internal state (beyond trivial focus/press)
- Do NOT contain game logic
- Do NOT infer intent from usage

They render. That's it.

### 2. No Style Escape Hatches

Primitives accept **semantic props only**. No arbitrary styles.

```typescript
// ❌ FORBIDDEN
<View style={{ padding: 12 }}>

// ❌ FORBIDDEN
<View className="my-custom-class">

// ✅ ALLOWED
<View padding="md">
```

### 3. No Escape Hatches. Period.

If a game needs canvas, shaders, WebGL, or imperative drawing:

> **"This game is not compatible with the SecondSun platform."**

---

## Available Primitives

### View

Base layout container. Replaces `<div>`.

```typescript
import { View } from '@secondsuntech/games-sdk/ui';

<View padding="md" background="surface" radius="md">
  <Text>Content</Text>
</View>

// Computed positioning from game logic
<View x={computedX} y={computedY} scale={scale}>
  <Text>Positioned</Text>
</View>
```

**Props:**
- `padding`, `paddingX`, `paddingY`, `margin` - Spacing tokens
- `background` - Color token
- `radius` - Radius token
- `flex` - Flex grow
- `x`, `y`, `scale`, `opacity`, `rotation` - Computed positioning
- `accessibilityLabel`, `accessibilityRole`, `testID`

### Text

All text rendering. Replaces `<p>`, `<span>`, `<h1>`, etc.

```typescript
import { Text } from '@secondsuntech/games-sdk/ui';

<Text>Hello world</Text>

<Text size="heading" weight="bold" color="primary">
  Important Title
</Text>

<Text numberOfLines={2}>
  This long text will be truncated...
</Text>
```

**Auto-scales with `fontScale` from accessibility preferences.**

**Props:**
- `size` - `'caption' | 'body' | 'heading' | 'title'`
- `color` - Color token
- `weight` - `'normal' | 'medium' | 'bold'`
- `align` - `'left' | 'center' | 'right'`
- `numberOfLines` - Truncation limit
- `accessibilityRole`, `accessibilityHeadingLevel`

### Stack

Vertical or horizontal layout with constrained spacing.

```typescript
import { Stack } from '@secondsuntech/games-sdk/ui';

<Stack direction="vertical" spacing="md">
  <Text>Item 1</Text>
  <Text>Item 2</Text>
</Stack>

<Stack direction="horizontal" spacing="sm" align="center" justify="between">
  <Text>Left</Text>
  <Text>Right</Text>
</Stack>
```

**Props:**
- `direction` - `'vertical' | 'horizontal'`
- `spacing` - Spacing token
- `align` - `'start' | 'center' | 'end' | 'stretch'`
- `justify` - `'start' | 'center' | 'end' | 'between' | 'around'`
- `fill` - Whether to fill available space

### Spacer

Semantic spacing component.

```typescript
import { Spacer } from '@secondsuntech/games-sdk/ui';

<Stack direction="vertical">
  <Text>Above</Text>
  <Spacer size="lg" />
  <Text>Below</Text>
</Stack>
```

### Button

Primary interaction element. Replaces `<button>`.

```typescript
import { Button } from '@secondsuntech/games-sdk/ui';

<Button onPress={handleSubmit}>Submit</Button>

<Button variant="danger" onPress={handleDelete}>Delete</Button>

<Button size="lg" fullWidth onPress={handleContinue}>Continue</Button>
```

**Auto-expands hit target with `largerTouchTargets` preference.**

**Props:**
- `onPress` - Press handler
- `variant` - `'primary' | 'secondary' | 'danger'`
- `size` - `'sm' | 'md' | 'lg'`
- `disabled`, `fullWidth`

### ScrollView

Scrolling container.

```typescript
import { ScrollView } from '@secondsuntech/games-sdk/ui';

<ScrollView fill>
  <Stack direction="vertical" spacing="sm">
    {items.map(item => <Text key={item.id}>{item.name}</Text>)}
  </Stack>
</ScrollView>
```

**Props:**
- `direction` - `'vertical' | 'horizontal' | 'both'`
- `showScrollIndicators`
- `fill`

---

## Animation

Intent-based motion that respects `reduceMotion`.

```typescript
import { useMotion, useMotionStyle } from '@secondsuntech/games-sdk/ui';

function AnimatedCard({ visible }: { visible: boolean }) {
  const { idleStyle, activeStyle, motionEnabled } = useMotion('appear');
  
  // Or use convenience hook
  const style = useMotionStyle('appear', visible);
  
  return <View style={visible ? activeStyle : idleStyle}>...</View>;
}
```

**Motion Intents:**
- `'appear'` - Fade/slide in
- `'disappear'` - Fade/slide out
- `'emphasize'` - Scale up slightly
- `'feedback-success'` - Success pulse
- `'feedback-error'` - Error shake
- `'press'` - Press feedback
- `'hover'` - Hover feedback

---

## Computed Positioning Pattern

Games compute values, SDK applies them:

```typescript
// Game computes animation values using any library
const scale = mySpringLibrary({
  from: 0.8,
  to: 1.0,
  time: now,
});

// SDK renders
<View scale={scale}>
  <Text>Nice</Text>
</View>
```

For complex layouts (hex grids, etc.), games compute positions:

```typescript
<View>
  {cells.map(c => (
    <View key={c.id} x={c.x} y={c.y}>
      <Cell />
    </View>
  ))}
</View>
```

The SDK doesn't know it's a hex grid. It just renders.

---

## Next Steps

- [[Theme System]] - Token definitions
- [[Core Concepts]] - SDK philosophy
- [[Best Practices]] - Usage patterns
