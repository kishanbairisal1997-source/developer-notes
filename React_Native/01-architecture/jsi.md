# JSI (JavaScript Interface)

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
JSI is the foundation of the New Architecture.

## 2. What is it?
A lightweight C++ API that lets native code and a JavaScript engine work with each other directly. JS can hold a reference to a C++ object and call its methods.

## 3. Why do we need it?
To remove mandatory serialization and asynchrony, and to avoid tying React Native to one engine.

## 4. How does it work internally?
C++ exposes **host objects** and **host functions** to the JS runtime. When JS accesses one, the engine calls the C++ code on the same thread. Values are converted through JSI types, not through a JSON message queue.

## 5. Step-by-step explanation
1. Native code installs an object into the JS runtime.
2. JS gets a reference to it.
3. JS calls a method.
4. C++ runs immediately and returns a value or a Promise.
5. If the work is slow, C++ moves it to a background thread and resolves the Promise later on the JS thread.

## 6. Syntax and code examples
A minimal host function:
```cpp
#include <jsi/jsi.h>
using namespace facebook;

void install(jsi::Runtime &rt) {
  auto add = jsi::Function::createFromHostFunction(
    rt, jsi::PropNameID::forAscii(rt, "nativeAdd"), 2,
    [](jsi::Runtime &rt, const jsi::Value &, const jsi::Value *args, size_t count) -> jsi::Value {
      if (count < 2) throw jsi::JSError(rt, "Two numbers required");
      return jsi::Value(args[0].asNumber() + args[1].asNumber());
    });
  rt.global().setProperty(rt, "nativeAdd", std::move(add));
}
```
App developers normally use TurboModules or Expo Modules instead of writing raw JSI.

## 7. Real-world examples
Fast key-value storage (MMKV), camera frame processing (VisionCamera) and animation worklets (Reanimated) rely on direct JS to native access.

## 8. Diagrams
```mermaid
flowchart TD
  A[JS code] --> B[Engine: Hermes]
  B <--> C[JSI C++ API]
  C <--> D[Host objects]
  D <--> E[Kotlin / Swift / C++]
```

## 9. Common mistakes and best practices
- Mistake: running slow work in a synchronous call. It freezes the JS thread.
- Mistake: touching `jsi::Runtime` from another thread. It is not thread safe.
- Best practice: synchronous only for very quick operations.

## 10. Performance and security
Calls are cheap but not free, so avoid thousands of tiny ones in a loop. Check argument types in C++, because a bad access can crash the whole app.

## 11. Interview questions
**Q: Is JSI the same as a TurboModule?**
No. JSI is the low-level mechanism. TurboModules are a module system built on it.

**Q: Does JSI remove threads?**
No. It changes how code calls across layers, not the need to schedule work correctly.

## 12. Quick revision cheat sheet
C++ interface, direct references, sync possible, engine independent, not thread safe.
