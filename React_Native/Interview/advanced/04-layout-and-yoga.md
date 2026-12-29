# React Native Layout and Yoga

## 1. Introduction

Layout determines where a component appears and how much space it receives. React Native uses Yoga, a cross-platform layout engine based on Flexbox concepts, to calculate layout before native views are positioned.

## 2. What is Yoga?

Yoga is a layout engine used by React Native to calculate dimensions and positions from style constraints. It does not draw pixels itself. It calculates layout metrics; native platform views are then mounted and rendered by Android or iOS.

```mermaid
flowchart TD
  A[React component tree] --> B[Style constraints]
  B --> C[Yoga layout calculation]
  C --> D[Positions and dimensions]
  D --> E[Native view mounting]
  E --> F[Screen]
```

## 3. Flexbox in React Native

React Native supports Flexbox, but defaults differ from the web:
- `flexDirection` defaults to `column` (web Flexbox defaults to `row`).
- `flexShrink` defaults differ; set it explicitly when layout depends on it.
- `position` supports `relative` and `absolute`; do not assume every web CSS property exists.
- Styles are JavaScript objects, not CSS text.
- No browser cascade, selectors, or CSS media queries.

```tsx
import {StyleSheet, View, Text} from 'react-native';

export function ProfileCard() {
  return (
    <View style={styles.card}>
      <View style={styles.avatar}><Text>KB</Text></View>
      <View style={styles.details}>
        <Text style={styles.name}>Kishan</Text>
        <Text numberOfLines={2}>React Native Developer</Text>
      </View>
    </View>
  );
}

const styles = StyleSheet.create({
  card: {
    flexDirection: 'row',
    alignItems: 'center',
    padding: 16,
    gap: 12,
  },
  avatar: {
    width: 48,
    height: 48,
    borderRadius: 24,
    alignItems: 'center',
    justifyContent: 'center',
  },
  details: {flex: 1, minWidth: 0},
  name: {fontWeight: '700'},
});
```

## 4. Step-by-step layout reasoning

When a layout looks wrong, inspect constraints in this order:
1. Does the parent have a measurable size?
2. Is the main axis correct?
3. Are `flex`, `flexGrow`, `flexShrink`, and `flexBasis` appropriate?
4. Is a child missing `minWidth: 0` or `flex: 1`?
5. Is absolute positioning removing the child from normal flow?
6. Are text wrapping, font scaling, and safe areas accounted for?

## 5. Responsive UI

Do not build every screen around one hardcoded phone width. Use flexible dimensions, constraints, breakpoints, and measured containers.

```tsx
import {useWindowDimensions, View} from 'react-native';

export function ResponsiveGrid() {
  const {width} = useWindowDimensions();
  const columns = width >= 900 ? 3 : width >= 600 ? 2 : 1;

  return (
    <View style={{flexDirection: 'row', flexWrap: 'wrap'}}>
      {Array.from({length: 6}, (_, index) => (
        <View
          key={index}
          style={{width: `${100 / columns}%`, padding: 8}}
        />
      ))}
    </View>
  );
}
```

`useWindowDimensions` updates when the window changes (rotation, split-screen, foldable posture). Prefer it over reading dimensions once at module initialization.

### Dimensions and PixelRatio

- Layout dimensions are generally expressed in density-independent points (iOS points / Android dp-like units).
- `PixelRatio.get()` reports the device pixel density multiplier.
- `PixelRatio.roundToNearestPixel()` can align a dimension to the physical pixel grid.
- Use `Dimensions.get('window')` for a snapshot; use `useWindowDimensions` in responsive components.

## 6. Accessibility and text

Allow font scaling unless there is a strong, justified reason not to. Avoid fixed-height text containers. Test long translations, large accessibility font settings, landscape, tablets, and small devices. Respect safe areas and keyboard insets.

## 7. Performance and layout optimization

- Keep component trees understandable; avoid unnecessary wrapper views.
- Use `StyleSheet.create` for organization and stable style definitions (it is not a magical performance switch).
- Avoid measuring layout repeatedly when a static flex layout works.
- Avoid expensive state updates in `onLayout`.
- Virtualize long lists rather than rendering hundreds of rows at once.
- Profile on physical devices and release builds.

## 8. Common mistakes

- Using web CSS properties unsupported by React Native.
- Assuming `flexDirection: 'row'` is the default.
- Hardcoding screen width at module load.
- Giving text a fixed height.
- Forgetting `minWidth: 0` in row layouts with long text.
- Using absolute positioning for a layout that should flow naturally.

## 9. Interview questions

**Q1. What does Yoga do?**  
Yoga calculates layout positions and dimensions from style constraints. It is not the graphics renderer; native views display the result.

**Q2. How is React Native Flexbox different from web Flexbox?**  
The default direction is column in React Native, styles are JS objects, and browser CSS features such as selectors and media queries do not apply. Always check the RN style reference.

**Q3. Why use useWindowDimensions instead of Dimensions at the top of a file?**  
The hook subscribes to window changes and triggers updates, so responsive components adapt to rotation, split screen, and resizing.

## 10. Quick revision cheat sheet

- Yoga calculates layout; native UI draws it.
- React Native Flexbox defaults to column.
- Prefer flex constraints over hardcoded screen widths.
- Use `useWindowDimensions` for responsive UI.
- Test font scaling, safe areas, keyboard, tablets, and rotation.
- Fixed-height text is a common accessibility bug.
