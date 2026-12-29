# Layout and Yoga

**Yoga** is the engine that calculates Flexbox layout on both platforms.

| | React Native | Web |
|---|---|---|
| Default `flexDirection` | column | row |
| Units | density-independent numbers, % | px, rem, and more |
| Styles | JS objects, little inheritance | CSS cascade |

```tsx
const { width } = useWindowDimensions();   // updates on rotation
const columns = width > 600 ? 3 : 2;
```
- `flex: 1` fills available space.
- `justifyContent` works on the main axis, `alignItems` on the cross axis.
- `PixelRatio.get()` gives pixels per unit; `StyleSheet.hairlineWidth` draws thin lines.
- Use safe area insets (`react-native-safe-area-context`) for notches.

**Optimize:** fewer nested views, avoid layout changes on every frame, animate `transform` and `opacity`.

**Mistake:** reading `Dimensions.get` once at the top of a file.
