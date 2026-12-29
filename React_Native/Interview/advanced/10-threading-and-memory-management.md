# React Native Threading and Memory Management

## 1. Introduction

React Native apps use JavaScript execution and native platform execution. Smoothness depends on not blocking the work needed to respond to input and draw frames.

## 2. Threading model

A useful conceptual model:
- **JS thread/runtime:** executes application JavaScript and React logic.
- **UI/main thread:** handles native view operations and user input.
- **Native modules/background executors:** perform platform or expensive tasks away from the UI thread when designed to do so.
- **Render/layout work:** coordinated through React Native's renderer and Yoga; exact scheduling varies by architecture and version.

Do not memorize the outdated simplification that all native work always happens on one “native modules thread.”

```mermaid
flowchart TD
  JS[JS runtime: React and app logic] --> R[Renderer / Shadow Tree]
  R --> U[UI thread: native views and input]
  JS --> N[Native module API]
  N --> W[Platform worker / SDK]
  W --> JS
```

## 3. What causes jank?

If JavaScript performs a long synchronous task, it cannot process JS events promptly. If the UI thread is blocked by expensive layout, drawing, or native work, frames can be missed. A network request may be asynchronous, but JSON parsing or large transformations after the response can still consume JS time.

## 4. Move work appropriately

- Use native APIs or workers for expensive platform operations where appropriate.
- Chunk large JS computations and yield between chunks.
- Avoid repeated large JSON transformations on interaction paths.
- Use optimized native libraries for image processing, crypto, and database work.
- Never block the main thread with disk or network operations.

## 5. Memory management

JavaScript engines use garbage collection for unreachable JS objects. Native memory has its own ownership and lifecycle rules. A JS object can retain a native resource indirectly, and native listeners can retain callbacks.

Common leak patterns:
- Event listeners never removed.
- Timers or intervals continue after unmount.
- Subscriptions are not unsubscribed.
- Large closures retain data.
- Navigation caches keep heavy screen data.
- Image references and native views are retained.
- Long-lived global stores accumulate unbounded data.

```tsx
useEffect(() => {
  const subscription = AppState.addEventListener('change', handleAppState);
  const timer = setInterval(refresh, 60_000);

  return () => {
    subscription.remove();
    clearInterval(timer);
  };
}, []);
```

## 6. Debugging memory

1. Reproduce a repeatable navigation/action cycle.
2. Record baseline memory.
3. Repeat the cycle many times.
4. Inspect JS heap and native allocations separately.
5. Look for retained objects, listeners, images, and views.
6. Fix ownership/cleanup and repeat the same test.

## 7. Interview questions

**Q1. What happens if the JS thread is blocked?**  
JavaScript-driven work such as event handling, state updates, and JS animations can be delayed. Native UI may continue to draw some already-mounted content, but interactions and updates can feel frozen.

**Q2. How do you prevent listener leaks?**  
Register listeners in an effect or lifecycle owner and return cleanup that removes the exact subscription. Avoid global registration without a clear owner.

**Q3. Are memory leaks only JavaScript problems?**  
No. Native views, image buffers, SDK objects, listeners, and retained bridge/JSI references can leak native memory too. Inspect both heaps.

## 8. Quick revision cheat sheet

- JS thread and UI thread have different responsibilities.
- Long synchronous JS work delays JS events.
- UI-thread blocking causes missed frames.
- Clean up timers, listeners, and subscriptions.
- Profile JS and native memory separately.
- Reproduce leaks with repeatable navigation cycles.
