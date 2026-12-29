# Performance Optimization

**First measure** in a release build.

**Re-renders:** keep state close to where it is used; use `memo`, `useCallback` and `useMemo` where measurement shows a benefit (React Compiler can automate much of this).

**Lists**
```tsx
const renderItem = useCallback(({ item }) => <Row item={item} />, []);
<FlatList data={data} renderItem={renderItem}
  keyExtractor={item => item.id} initialNumToRender={10} windowSize={7} />
```
Use `getItemLayout` for fixed row heights. **FlashList** recycles views; version 2 is for the New Architecture.

**Startup:** import less at launch, lazy load screens, defer SDK setup, shrink images and bundle.

**Animations:** use Reanimated or the native driver.

**Interview:** *Why does a list stutter?* Heavy rows, unstable props, large images or a busy JS thread.
