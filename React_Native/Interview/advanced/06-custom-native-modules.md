# Custom Native Modules in React Native

## 1. Introduction

A native module exposes platform functionality to JavaScript. Most apps should first look for a maintained library. A custom module is justified when the app needs a platform SDK, hardware API, performance-sensitive operation, or capability not adequately exposed by an existing package.

## 2. What is a native module?

JavaScript cannot directly call arbitrary Kotlin, Java, Swift, or Objective-C functions. React Native provides module systems that define a boundary and expose selected native methods to JS.

Examples:
- Integrating a bank's payment SDK.
- Reading a hardware sensor.
- Calling an enterprise device-management API.
- Wrapping a native encryption or document-scanning SDK.

## 3. Legacy modules vs TurboModules

| Legacy Native Module | TurboModule |
|---|---|
| Bridge-based module system | New Architecture module system |
| Dynamic/legacy registration patterns | Typed spec and Codegen |
| Serialized asynchronous boundary | JSI-based infrastructure |
| Existing apps may still use interop | Designed for New Architecture |

Do not copy old `NativeModules` examples into a new module without checking the RN version. The New Architecture is the current direction.

## 4. TurboModule workflow

1. Define a typed JS/TS specification.
2. Configure `codegenConfig` in package metadata.
3. Run the project's codegen/build process.
4. Implement the generated interface in Kotlin/Java for Android and Objective-C++/Objective-C or Swift integration for iOS.
5. Register the module using the version-specific generated provider pattern.
6. Rebuild the native app; Metro reload alone cannot add native code.
7. Test threading, errors, lifecycle, and both platforms.

Example spec:

```ts
// specs/NativeDeviceInfo.ts
import type {TurboModule} from 'react-native';
import {TurboModuleRegistry} from 'react-native';

export interface Spec extends TurboModule {
  getDeviceName(): Promise<string>;
}

export default TurboModuleRegistry.getEnforcing<Spec>('NativeDeviceInfo');
```

Example config shape (verify exact naming against the RN release):

```json
{
  "codegenConfig": {
    "name": "NativeDeviceInfoSpec",
    "type": "modules",
    "jsSrcsDir": "specs",
    "android": {"javaPackageName": "com.example.deviceinfo"}
  }
}
```

## 5. Android implementation concepts

Android native modules are commonly implemented in Kotlin or Java and registered through the generated TurboModule package/provider flow. The exact base class and generated names depend on the RN version.

Illustrative Kotlin logic (not a complete drop-in registration class):

```kotlin
fun readDeviceName(): String {
  return android.os.Build.MODEL ?: "Unknown device"
}
```

For asynchronous or blocking operations, do not perform expensive I/O on the UI thread. Use an appropriate executor/coroutine strategy and marshal results safely through the module API.

## 6. iOS implementation concepts

iOS modules commonly use Objective-C++ glue with Swift implementation where appropriate. Swift can be called from Objective-C/Objective-C++ through a bridging interface, but the generated module integration must match the selected React Native version.

Illustrative Swift logic:

```swift
import UIKit

@objc(DeviceInfoService)
final class DeviceInfoService: NSObject {
  @objc func deviceModel() -> String {
    return UIDevice.current.model
  }
}
```

This demonstrates native logic only; it is not the complete TurboModule registration implementation.

## 7. Threading and API design

- Keep the JS-facing API small and stable.
- Document whether methods are asynchronous.
- Do not block the main/UI thread with disk, network, or CPU-heavy work.
- Validate every input from JavaScript.
- Return structured errors with stable codes.
- Avoid leaking native objects whose lifecycle is unclear.
- Be explicit about permissions and user consent.

## 8. Testing and debugging

Test:
- Android and iOS release builds.
- Cold start and repeated calls.
- Permission denied/revoked.
- App background/foreground transitions.
- Invalid input and native exceptions.
- Concurrent calls and cancellation behavior.
- New Architecture and minimum supported RN version.

When a module fails, inspect codegen output, native build logs, package registration, autolinking configuration, and platform-specific logs.

## 9. Common mistakes

- Assuming a JS-only reload installs native code.
- Performing blocking work on the main thread.
- Exposing too much native surface area.
- Failing to validate JS input.
- Implementing only Android or only iOS while advertising cross-platform support.
- Using an old bridge module pattern without confirming interop support.
- Forgetting to rebuild after native changes.

## 10. Interview questions

**Q1. When would you create a custom native module?**  
When a required platform API or SDK is not exposed by React Native or a maintained package, or when a specialized native implementation is required. I first assess maintenance, architecture compatibility, security, and whether a community package is sufficient.

**Q2. What does Codegen solve?**  
It generates native bindings from a typed JS/TS specification. This makes the contract explicit and reduces handwritten glue and type mismatches.

**Q3. Can OTA install a native module?**  
No. Native module code is part of the app binary. Users need a new store-distributed build containing the module before JS can call it.

## 11. Quick revision cheat sheet

- Native module = selected native capability exposed to JS.
- TurboModules are the New Architecture module system.
- Codegen generates typed native interfaces.
- Native code changes require a rebuild.
- Never block the UI thread.
- Validate inputs and normalize errors.
- Test both platforms and release builds.
