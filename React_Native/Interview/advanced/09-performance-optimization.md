# React Native Performance Optimization

## 1. Introduction

Performance is how quickly the app starts, responds to input, scrolls, renders, and completes work without excessive battery or memory use. Senior developers measure bottlenecks before changing code.

## 2. Performance dimensions

- Startup time: process launch to usable screen.
- Interaction latency: tap to visible response.
- Frame rate: smooth animations and scrolling.
- Network latency: request/response time.
- Memory: JS heap, native heap, images, caches.
- Battery: background work, polling, location, timers.

## 3. Measure before optimizing

Use release builds on representative physical devices. Development mode adds overhead. Combine:
- React DevTools / Profiler for render behavior.
- Android Studio Profiler and Logcat.
- Xcode Instruments and Console.
- Flipper where compatible with the RN version and project setup.
- Production crash/performance monitoring.

Set a baseline and compare after each change.

## 4. Reduce unnecessary renders

```tsx
const OrderRow = React.memo(function OrderRow({title, onPress}: {
  title: string;
  onPress: () => void;
}) {
  return <Pressable onPress={onPress}><Text>{title}</Text></Pressable>;
});
```

Use `React.memo`, `useMemo`, and `useCallback` when profiling shows they prevent meaningful work. They have costs and do not automatically make every component faster. Keep state close to where it is used and avoid passing frequently changing broad objects through large trees.

## 5. FlatList optimization

```tsx
<FlatList
  data={orders}
  keyExtractor={item => item.id}
  renderItem={renderOrder}
  initialNumToRender={8}
  windowSize={7}
  maxToRenderPerBatch={8}
  updateCellsBatchingPeriod={50}
  removeClippedSubviews
/>
```

These are tuning examples, not universal values. Measure blank areas, memory, and scroll smoothness on low-end devices. Ensure stable keys, lightweight rows, fixed `getItemLayout` only when item dimensions are truly predictable, and avoid nesting virtualized lists in problematic ways.

### FlashList

FlashList can improve large-list performance through recycling and layout strategies. Check the current major version's migration guide and API; configuration differs across releases. Do not assume FlashList is always faster for small lists.

## 6. Images

- Request appropriately sized assets.
- Use caching and efficient formats.
- Avoid decoding huge images into small thumbnails.
- Release references to screens and image data when no longer needed.
- Avoid putting many full-resolution images in memory simultaneously.

## 7. Startup optimization

- Defer noncritical work until after the first useful screen.
- Avoid expensive synchronous initialization.
- Reduce unnecessary native package initialization.
- Use Hermes where supported and benchmark.
- Optimize bundle size and assets.
- Cache safe, non-sensitive startup data.
- Avoid blocking the first render on nonessential network requests.

## 8. Common mistakes

- Optimizing based on development mode only.
- Wrapping every component in `memo`.
- Using unstable keys such as array indexes for reorderable data.
- Performing heavy parsing on the JS thread.
- Rendering huge lists inside a ScrollView.
- Loading original-size images into thumbnail views.
- Ignoring slow Android devices.

## 9. Interview questions

**Q1. A FlatList stutters. What do you investigate?**  
Profile row render cost, key stability, list configuration, image decoding, expensive selectors, JS-thread work, layout measurement, and device capability. Test release builds and use fixed item layout only if dimensions are deterministic.

**Q2. Does useCallback always improve performance?**  
No. It adds dependency tracking and memoization overhead. It helps when stable function identity prevents meaningful child renders or effect re-subscriptions.

**Q3. How do you optimize app startup?**  
Measure startup phases, reduce synchronous work and eager initialization, defer noncritical modules, optimize bundle/assets, use cached safe data, and benchmark on real devices.

## 10. Quick revision cheat sheet

- Measure first; optimize the bottleneck.
- Profile release builds on real devices.
- Keep list rows cheap and keys stable.
- Use memoization selectively.
- Resize and cache images.
- Defer noncritical startup work.
- Watch JS thread, UI thread, memory, and network separately.
