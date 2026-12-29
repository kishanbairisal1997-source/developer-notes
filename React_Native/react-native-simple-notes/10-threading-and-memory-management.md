# Threading and Memory

| Thread | Work |
|---|---|
| UI (main) | touches, drawing, mounting views |
| JavaScript | your React code and logic |
| Background | native work, some layout |

Blocking JS delays your handlers. Blocking UI freezes the screen.

**Memory leaks:** memory that is no longer needed but still referenced.
```ts
useEffect(() => {
  const sub = AppState.addEventListener('change', onChange);
  const id = setInterval(poll, 5000);
  return () => { sub.remove(); clearInterval(id); };
}, []);
```
**Common causes:** listeners, timers, sockets, growing caches, large images.

**Tools:** React Native DevTools memory panel, Android Studio Profiler, Xcode Instruments.
