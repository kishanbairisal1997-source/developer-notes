# Hermes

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
Your JavaScript needs an engine to run it. React Native's is Hermes.

## 2. What is it?
A JavaScript engine built for React Native. It has been the default since 0.70, and the newer **Hermes V1** is the default since 0.84.

## 3. Why do we need it?
Phones need fast startup and low memory more than peak desktop-style speed.

## 4. How does it work internally?
In release builds, JavaScript is compiled to **bytecode at build time**, so the device does not parse source on launch. Hermes runs without a JIT compiler and has a generational garbage collector that does much of its work concurrently.

## 5. Step-by-step explanation
1. Metro bundles your files.
2. Babel transforms syntax.
3. The Hermes compiler produces bytecode.
4. The app ships the bytecode.
5. The device loads and runs it.

## 6. Syntax and code examples
```ts
const usingHermes = () => !!(globalThis as any).HermesInternal;
```
Debug with **React Native DevTools** (press `j` in the Metro terminal). Flipper is no longer the recommended tool.

## 7. Real-world examples
A large app with slow launch on low-end Android: check bundle size, imports at startup and Hermes profiles.

## 8. Diagrams
```mermaid
flowchart LR
  A[TS / JS] --> B[Metro + Babel] --> C[Bytecode] --> D[Hermes on device]
```

## 9. Common mistakes and best practices
- Mistake: measuring performance in a debug build.
- Mistake: assuming every new JS or `Intl` feature exists. Verify on your version.
- Keep source maps for every release so crash reports are readable.

## 10. Performance and security
Bytecode is **not encryption**. Strings, including API keys, can be extracted. Keep secrets on your server.

## 11. Interview questions
**Q: Why does bytecode improve startup?**
Parsing and compiling happen on the build machine instead of the user's phone.

**Q: Is Hermes part of the New Architecture?**
They are separate. Hermes runs JS; JSI is the interface to the engine.

## 12. Quick revision cheat sheet
Build-time bytecode, no JIT, concurrent generational GC, not a security layer.
