# Fabric Renderer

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
Fabric turns your React components into real native views.

## 2. What is it?
The New Architecture's rendering system, with its core written in C++ and shared by Android and iOS.

## 3. Why do we need it?
To support synchronous layout reads and React concurrent features, and to share more logic across platforms.

## 4. How does it work internally?
Three phases:
1. **Render:** React runs components and creates a C++ **shadow tree**.
2. **Commit:** Yoga calculates layout and the new tree becomes the next one to show.
3. **Mount:** differences are applied to native views on the main thread.

Shadow trees are immutable: an update clones the changed nodes and shares the rest.

## 5. Step-by-step explanation
1. State changes.
2. React renders affected components.
3. Fabric builds a new tree revision.
4. Yoga computes positions and sizes.
5. Old and new trees are compared.
6. Only the differences are mounted.

## 6. Syntax and code examples
Measuring before paint:
```tsx
const ref = useRef<View>(null);
const [height, setHeight] = useState(0);

useLayoutEffect(() => {
  ref.current?.measureInWindow((_x, _y, _w, h) => setHeight(h));
}, []);
```
Keeping input responsive:
```tsx
const [isPending, startTransition] = useTransition();
const onChange = (text: string) => {
  setQuery(text);                               // urgent
  startTransition(() => setFilter(text));       // can be interrupted
};
```

## 7. Real-world examples
Dropdowns and tooltips without flicker, and product filtering that does not block typing.

## 8. Diagrams
```mermaid
flowchart LR
  A[setState] --> B[Render: shadow tree]
  B --> C[Commit: Yoga layout]
  C --> D[Mount: diff to native views]
```

## 9. Common mistakes and best practices
- Mistake: expecting `useTransition` to make rendering faster. It changes priority.
- Mistake: relying on a layout-only `View` existing natively. **View flattening** may remove it.
- Use `collapsable={false}` when a native child must exist.

## 10. Performance and security
Keep trees shallow, memoize expensive list rows and avoid unnecessary state at the top of the screen. Never hide sensitive data with styling only; do not render it.

## 11. Interview questions
**Q: What is the shadow tree?**
A C++ representation of the UI with props and layout, used to calculate what to mount.

**Q: Why does immutability matter here?**
Trees can be read safely and compared, and React can prepare an update without changing what is on screen.

## 12. Quick revision cheat sheet
Render, commit, mount. C++ shadow tree, Yoga layout, view flattening, concurrent React.
