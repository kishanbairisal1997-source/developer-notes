# React Native Old Architecture vs New Architecture

> Learning path: JavaScript-to-native communication → rendering → native modules → production migration.

## Table of contents
- [1. Introduction](#1-introduction)
- [2. What is the architecture?](#2-what-is-the-architecture)
- [3. Legacy architecture](#3-legacy-architecture)
- [4. New Architecture](#4-new-architecture)
- [5. How rendering works](#5-how-rendering-works)
- [6. Hermes](#6-hermes)
- [7. Practical migration checklist](#7-practical-migration-checklist)
- [8. Interview questions](#8-interview-questions)
- [9. Quick revision cheat sheet](#9-quick-revision-cheat-sheet)

## 1. Introduction

React Native is not a web page inside a mobile browser. React components describe a UI, but the visible controls are native platform views. The architecture is the machinery that connects React's JavaScript work to Android and iOS.

As a developer, learn this topic to understand slow interactions, native SDK integration, layout bugs, startup performance, and compatibility problems during upgrades.

## 2. What is the architecture?

The architecture is the set of systems that coordinate:
1. JavaScript execution and React rendering.
2. Communication between JavaScript and native platform code.
3. Layout calculation.
4. Creation, update, and deletion of native views.
5. Access to platform features such as camera, location, storage, and notifications.

## 3. Legacy architecture

### 3.1 The Bridge

The Bridge was an asynchronous communication layer between the JavaScript runtime and native modules. Calls and events were represented as serializable data, queued, and passed between the JS and native sides.

```mermaid
flowchart LR
  A[React components / JS] --> B[JS Native Modules]
  B --> C[Bridge queue]
  C --> D[Serialization]
  D --> E[Native modules / UI Manager]
  E --> F[Android or iOS views]
  F -->|events| C
```

A simplified example: JavaScript asks for device information. The request is queued and delivered to native code. Native code performs the work and sends a result or event back.

**Why it mattered:** batching asynchronous messages made cross-platform communication possible, but serialization and queue coordination could become bottlenecks, especially for chatty APIs or high-frequency UI updates.

The Bridge was not simply “slow in every app.” Many applications performed well. The limitation was the communication model and the difficulty of coordinating synchronous work and concurrent rendering.

### 3.2 Legacy Native Modules

A native module exposed platform functionality to JavaScript. Historically, modules were registered and invoked through the Bridge. The JavaScript side often interacted with promise-based methods or events.

## 4. New Architecture

React Native 0.76 made the New Architecture enabled by default for new and upgraded projects. React Native 0.82 removed the Legacy Architecture opt-out. Check the exact React Native version used by your project before applying migration instructions.

### 4.1 JSI (JavaScript Interface)

JSI is a C++ interface that allows a JavaScript engine and native C++ code to interact through JavaScript runtime objects. It removes the requirement that every interaction be serialized as a Bridge message.

JSI is an interface, not a replacement JavaScript engine and not a networking protocol. A JSI-powered library can expose host objects or functions to JavaScript. Whether an operation is synchronous or asynchronous depends on the API design and thread-safety requirements.

```mermaid
flowchart LR
  JS[JavaScript runtime] <-->|JSI / C++ interface| CPP[C++ host objects]
  CPP --> AND[Android platform code]
  CPP --> IOS[iOS platform code]
```

### 4.2 Fabric renderer

Fabric is React Native's New Architecture renderer. It modernizes how React's render output becomes native UI.

High-level stages:
1. React produces an element tree.
2. React Native creates/updates an internal Shadow Tree.
3. Yoga calculates layout constraints and positions.
4. The renderer commits changes.
5. Native views are mounted or updated on the UI thread.

Fabric supports modern React capabilities and more consistent coordination between React and native rendering. Do not assume all rendering work happens on one thread.

### 4.3 TurboModules

TurboModules are the New Architecture native module system. They support lazy loading and use JSI-based communication. A module can be loaded when first needed rather than eagerly initializing every module at startup.

Example use cases:
- Secure device storage.
- A proprietary payment SDK.
- Hardware-specific capabilities.
- A native database or cryptographic operation.

### 4.4 Codegen

Codegen generates native interfaces and glue code from typed JavaScript/TypeScript specifications. This reduces handwritten interface mismatch and makes the contract between JS and native code explicit.

Illustrative TurboModule spec:

```ts
// specs/NativeDeviceInfo.ts
import type {TurboModule} from 'react-native';
import {TurboModuleRegistry} from 'react-native';

export interface Spec extends TurboModule {
  getDeviceName(): Promise<string>;
}

export default TurboModuleRegistry.getEnforcing<Spec>('NativeDeviceInfo');
```

The exact codegen configuration and native implementation steps depend on the React Native release and platform template. Follow the documentation for the version pinned by the app.

### 4.5 Legacy interoperability

The New Architecture includes interoperability mechanisms so many older native modules can continue to work while teams migrate. Interoperability is a migration aid, not a reason to ignore unmaintained dependencies indefinitely. Test critical libraries on both platforms.

## 5. How rendering works

```mermaid
sequenceDiagram
  participant R as React / JS
  participant F as Fabric
  participant Y as Yoga
  participant U as UI thread
  R->>F: Render/update component tree
  F->>F: Build Shadow Tree
  F->>Y: Calculate layout
  Y-->>F: Layout metrics
  F->>U: Commit and mount mutations
  U-->>R: Native events / state updates
```

Example:

```tsx
import React from 'react';
import {Pressable, Text, View} from 'react-native';

export function SaveButton() {
  return (
    <View>
      <Pressable accessibilityRole="button" onPress={() => console.log('saved')}>
        <Text>Save changes</Text>
      </Pressable>
    </View>
  );
}
```

Your component code remains familiar. The internal renderer and native-module infrastructure are what change.

## 6. Hermes

Hermes is an open-source JavaScript engine optimized for React Native. It can improve startup and memory characteristics through features such as ahead-of-time bytecode compilation in the build pipeline and engine-specific optimizations.

Important distinctions:
- React Native is the framework.
- Hermes is a JavaScript engine.
- JSI is an interface between a JS runtime and native C++.
- Fabric is the renderer.
- TurboModules are the native module system.
- Codegen generates typed native bindings.

Do not describe Hermes as a compiler that converts TypeScript directly into native machine code. TypeScript is normally transpiled/stripped before runtime; Hermes executes JavaScript bytecode.

## 7. Practical migration checklist

1. Record the React Native version and enabled architecture.
2. Audit native dependencies and check their New Architecture support.
3. Upgrade React Native using the Upgrade Helper and release notes.
4. Rebuild Android and iOS from clean, reproducible environments.
5. Test navigation, gestures, animations, notifications, storage, camera, payments, and deep links.
6. Migrate custom native modules to TurboModules when justified.
7. Profile startup, memory, scrolling, and interaction latency before and after.
8. Keep a rollback/release plan for store builds; an OTA update cannot add missing native code.

## 8. Common mistakes and best practices

- **Mistake:** Saying “JSI makes every native call synchronous.” JSI enables direct runtime interaction; API threading and async behavior still matter.
- **Mistake:** Treating Fabric and TurboModules as the same thing. Fabric handles rendering; TurboModules expose native functionality.
- **Mistake:** Assuming New Architecture automatically makes every app faster. Poor React rendering, huge lists, image decoding, and expensive native work can still cause jank.
- **Best practice:** Measure real devices and release builds, not only development mode.
- **Best practice:** Keep native module APIs typed, small, documented, and thread-safe.

## 9. Interview questions

**Q1. What was the main limitation of the Bridge?**  
The Bridge used asynchronous, serialized message passing. Serialization and queue coordination added overhead and made high-frequency or synchronous interactions difficult. It was useful and enabled React Native's original model, but it constrained tighter JS/native integration.

**Q2. Explain JSI, Fabric, and TurboModules in one answer.**  
JSI is the C++ interface that allows a JS runtime to interact with native C++ objects. Fabric is the renderer responsible for coordinating React output and native views. TurboModules are the modern native-module system that uses the New Architecture infrastructure and supports lazy loading.

**Q3. Does the New Architecture remove all native threads?**  
No. JavaScript, UI, and native work still involve different execution contexts and platform threads. The architecture changes communication and rendering coordination; it does not eliminate concurrency concerns.

**Q4. What would you check if an app crashes after enabling the New Architecture?**  
I would isolate the failing platform and build configuration, inspect native crash logs, audit dependencies and custom modules, reproduce in a clean build, verify codegen output and native setup, then upgrade or replace incompatible libraries. I would not blindly disable architecture flags without checking the React Native version because newer releases may no longer support opting out.

## 10. Quick revision cheat sheet

| Term | Remember |
|---|---|
| Bridge | Legacy asynchronous serialized communication |
| JSI | C++ interface to the JavaScript runtime |
| Fabric | New renderer |
| TurboModules | New native module system |
| Codegen | Generates typed native bindings |
| Hermes | JavaScript engine |
| Yoga | Cross-platform layout engine |
| UI thread | Platform view updates and input |
| Key principle | Profile; architecture alone does not fix app-level bottlenecks |

**Senior-level summary:** The New Architecture modernizes the JS/native boundary and renderer. It improves the foundation for concurrent React and typed native integrations, but app performance still depends on component design, native work, data volume, and measurement.
