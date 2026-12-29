# Testing and Debugging

| Level | Tool |
|---|---|
| Unit | Jest |
| Component | React Native Testing Library |
| End to end | Maestro or Detox |

```tsx
test('increments', async () => {
  await render(<Counter />);
  await fireEvent.press(screen.getByText('Count: 0'));
  expect(screen.getByText('Count: 1')).toBeTruthy();
});
```
**Debugging:** React Native DevTools for JS, Android Studio and `adb logcat` for Android, Xcode for iOS. Add crash reporting and upload source maps and symbols.

**Tip:** test behaviour users see, not internal state.
