# Old Architecture vs New Architecture

## Table of contents
- [1. Introduction](#1-introduction)
- [2. What is it?](#2-what-is-it)
- [3. Why do we need it?](#3-why-do-we-need-it)
- [4. How does it work internally?](#4-how-does-it-work-internally)
- [5. Step-by-step explanation](#5-step-by-step-explanation)
- [6. Syntax and code examples](#6-syntax-and-code-examples)
- [7. Real-world examples](#7-real-world-examples)
- [8. Diagrams](#8-diagrams)
- [9. Common mistakes and best practices](#9-common-mistakes-and-best-practices)
- [10. Performance and security](#10-performance-and-security)
- [11. Interview questions](#11-interview-questions)
- [12. Quick revision cheat sheet](#12-quick-revision-cheat-sheet)

## 1. Introduction
Your JavaScript and the phone's native UI live in different worlds. "Architecture" means how those two worlds talk. This one idea explains most performance behaviour in React Native.

## 2. What is it?
- **Old (Legacy) Architecture:** JavaScript and native exchange serialized messages over the **Bridge**.
- **New Architecture:** JavaScript calls into C++ through **JSI**, with **Fabric** (renderer), **TurboModules** (native modules) and **Codegen** (type-safe glue).

**Current status:** the New Architecture has been the default since 0.76 and the only runtime option since 0.82. Later releases keep deleting legacy code. Learn the old one for interviews and for maintaining old apps.

## 3. Why do we need it?
The Bridge had three limits:
1. Everything was asynchronous, even reading one small value.
2. Data was serialized and copied on every crossing.
3. Native modules were set up at startup, used or not.

You could see this as blank areas in fast lists, layout "jumps" after measuring, and slower startup.

## 4. How does it work internally?
**Old:** JS creates a UI description, it is serialized, queued and sent over the Bridge, a shadow thread calculates layout with Yoga, and the main thread creates views.

**New:** React creates a shadow tree in C++ through JSI, Yoga calculates layout, and the finished changes are mounted on the main thread. Urgent work can run synchronously.

## 5. Step-by-step explanation
What happens when a user taps a button that changes text:
1. The main thread receives the touch.
2. The event is delivered to JavaScript.
3. `onPress` calls `setState`.
4. React renders and diffs.
5. Old: the diff is sent as messages. New: a new C++ shadow tree is committed.
6. The main thread updates the native view.

## 6. Syntax and code examples
Your component code stays the same. Only the machinery below changes.
```tsx
function Counter() {
  const [count, setCount] = useState(0);
  return <Button title={`Count: ${count}`} onPress={() => setCount(c => c + 1)} />;
}
```
You can check for Fabric while debugging (an internal flag, so do not build features on it):
```ts
const isFabric = (globalThis as any).nativeFabricUIManager != null;
```

## 7. Real-world examples
- **Tooltip positioning:** `useLayoutEffect` can measure and reposition before the user sees the wrong position.
- **Search screen:** `useTransition` keeps typing responsive while a large result list renders.
- **Migration:** an old payment SDK may rely on legacy APIs. Check library support before upgrading.

## 8. Diagrams
```mermaid
flowchart LR
  subgraph Old
    J1[JavaScript] -->|serialized, async| B[Bridge] --> N1[Native]
  end
  subgraph New
    J2[JavaScript] <-->|direct references| I[JSI / C++] <--> N2[Native]
  end
```

## 9. Common mistakes and best practices
- Mistake: "New Architecture makes every app fast." A slow render in your JS is still slow.
- Mistake: "Everything is synchronous now." It is possible, not automatic.
- Mistake: upgrading many versions at once. Go step by step and use the Upgrade Helper.
- Best practice: audit third-party native libraries first.

## 10. Performance and security
Less copying and lazy module loading help, but measure in a **release** build. Architecture does not change security: secrets in your JS bundle are still readable.

## 11. Interview questions
**Q: What was the main bottleneck of the Bridge?**
Asynchronous, serialized communication. Costs grew with message volume, and native code could not get an immediate answer from JS.

**Q: What are the parts of the New Architecture?**
JSI, Fabric, TurboModules and Codegen. Hermes is the usual engine but is a separate piece.

**Q: How would you migrate a large legacy app?**
Upgrade to a version that still allows switching, list native dependencies, replace or migrate unsupported ones, enable the New Architecture, test on real devices, then continue upgrading past 0.82.

## 12. Quick revision cheat sheet
| Topic | Old | New |
|---|---|---|
| Communication | Bridge | JSI |
| Renderer | Paper | Fabric |
| Modules | NativeModules, eager | TurboModules, lazy |
| Types | manual | Codegen |
| Calls | async | sync or async |
