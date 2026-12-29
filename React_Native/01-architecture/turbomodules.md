# TurboModules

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
TurboModules are how JavaScript uses native features such as storage, biometrics or device info.

## 2. What is it?
Native modules with a typed JS specification, accessed through JSI and created only when first used.

## 3. Why do we need it?
Legacy modules were set up eagerly, passed data over the Bridge and could drift from their JS types.

## 4. How does it work internally?
You write a spec. Codegen generates native interfaces from it. You implement them. At runtime, the first lookup creates the module and gives JS a reference.

## 5. Step-by-step explanation
1. Write `specs/NativeDeviceName.ts`.
2. Add `codegenConfig` to `package.json` (see [codegen](./codegen.md)).
3. Generate code.
4. Implement in Kotlin and Objective-C++/Swift.
5. Register the module and call it from JS.

## 6. Syntax and code examples
Spec:
```ts
import type { TurboModule } from 'react-native';
import { TurboModuleRegistry } from 'react-native';

export interface Spec extends TurboModule {
  getModel(): string;
}
export default TurboModuleRegistry.getEnforcing<Spec>('NativeDeviceName');
```
Android:
```kotlin
package com.myapp.device

import android.os.Build
import com.facebook.react.bridge.ReactApplicationContext
import com.myapp.specs.NativeDeviceNameSpec

class NativeDeviceNameModule(context: ReactApplicationContext) :
  NativeDeviceNameSpec(context) {
  override fun getName() = NAME
  override fun getModel(): String = Build.MODEL
  companion object { const val NAME = "NativeDeviceName" }
}
```
Android also needs a `BaseReactPackage` that returns the module, added in `MainApplication`. iOS needs a class conforming to the generated spec protocol. The custom native modules chapter will cover both in full.

## 7. Real-world examples
Wrapping a bank's payment SDK, a Bluetooth device SDK, or screenshot protection.

## 8. Diagrams
```mermaid
sequenceDiagram
  participant JS
  participant R as TurboModuleRegistry
  participant M as Native module
  JS->>R: getEnforcing("NativeDeviceName")
  R->>M: create on first use
  R-->>JS: reference
  JS->>M: getModel()
  M-->>JS: "Pixel"
```

## 9. Common mistakes and best practices
- Mistake: names that differ between spec and native code.
- Mistake: editing generated files.
- Use `get` (may return null) for optional modules and `getEnforcing` for required ones.
- Return Promises for slow work.

## 10. Performance and security
Lazy loading helps startup. Validate all arguments natively and never log tokens.

## 11. Interview questions
**Q: TurboModule or Fabric component?**
A module exposes functions. A Fabric component renders a native view.

**Q: Are TurboModule methods always synchronous?**
No. Return type decides: a Promise method is asynchronous, a plain value is synchronous.

## 12. Quick revision cheat sheet
Spec, Codegen, implement, register. Lazy, typed, JSI based. Spec filenames start with `Native`.
