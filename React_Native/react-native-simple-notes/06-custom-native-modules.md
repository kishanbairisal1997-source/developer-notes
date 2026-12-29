# Custom Native Modules

**When:** you need a native SDK or API that no good library covers.

**Steps (TurboModule):** write a spec, configure Codegen, implement natively, register.
```ts
// specs/NativeDeviceName.ts
import { TurboModule, TurboModuleRegistry } from 'react-native';
export interface Spec extends TurboModule { getModel(): string; }
export default TurboModuleRegistry.getEnforcing<Spec>('NativeDeviceName');
```
```json
"codegenConfig": { "name": "AppSpecs", "type": "modules", "jsSrcsDir": "specs",
  "android": { "javaPackageName": "com.myapp.specs" } }
```
```kotlin
class NativeDeviceNameModule(ctx: ReactApplicationContext) : NativeDeviceNameSpec(ctx) {
  override fun getName() = "NativeDeviceName"
  override fun getModel(): String = android.os.Build.MODEL
}
```
Android also needs a `BaseReactPackage` added in `MainApplication`. iOS implements the generated protocol in Objective-C++ (which can call Swift).

**Legacy vs Turbo:** Bridge and eager loading vs JSI, lazy loading and typed specs. Expo Modules is a simpler alternative in Swift and Kotlin.

**Mistakes:** slow work in synchronous methods; spec and native names not matching.
