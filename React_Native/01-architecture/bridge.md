# The Bridge (Legacy)

> **Legacy:** not used by current React Native. Read this to understand older apps and interview questions.

## Table of contents
- [1. Introduction](#1-introduction)
- [2. What is it?](#2-what-is-it)
- [3. Why did we need it?](#3-why-did-we-need-it)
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
The Bridge was the original messenger between JavaScript and native code.

## 2. What is it?
An asynchronous message queue. Each side sends a description of what it wants the other side to do.

## 3. Why did we need it?
JavaScript cannot call Kotlin or Swift directly. Something had to carry requests across.

## 4. How does it work internally?
A call becomes data: module ID, method ID and arguments. Calls are collected in a queue, **serialized** (turned into a JSON-like form), sent in batches, and decoded on the other side. Replies come back the same way.

## 5. Step-by-step explanation
1. JS calls `NativeModules.Battery.getLevel()`.
2. The call is queued and serialized.
3. Native decodes it and runs the method.
4. The result is serialized and queued back.
5. The JS Promise resolves.

## 6. Syntax and code examples
```js
import { NativeModules } from 'react-native';

async function readLevel() {
  const level = await NativeModules.Battery.getLevel(); // always async
  console.log(level);
}
```

## 7. Real-world examples
An `onScroll` handler updating an animation sent many messages per second: scroll event to JS, style update back. When JS was busy, the animation lagged behind the finger. This is why the native driver and Reanimated became popular.

## 8. Diagrams
```mermaid
sequenceDiagram
  participant JS
  participant Q as Bridge queue
  participant N as Native
  JS->>Q: serialized call
  Q->>N: batch
  N->>Q: serialized result
  Q->>JS: resolve Promise
```

## 9. Common mistakes and best practices
- Mistake: saying the Bridge is a thread. It is a communication mechanism between threads.
- Mistake: passing large base64 images across it.
- In legacy apps: pass file paths instead of file contents, and throttle frequent events.

## 10. Performance and security
Cost rises with message size and frequency. The Bridge was not a security boundary, so validate inputs in native code.

## 11. Interview questions
**Q: Why was the Bridge asynchronous?**
So neither side blocked while waiting. The trade-off was that no caller could get an immediate answer.

**Q: How did the native driver help?**
The animation description was sent once, then ran on the native side without per-frame JS messages.

## 12. Quick revision cheat sheet
Async, serialized, batched. Replaced by JSI. Symptoms: lag under heavy traffic.
