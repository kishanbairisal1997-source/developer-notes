# Old vs New Architecture

**What:** how JavaScript talks to native code.

| Old | New |
|---|---|
| Bridge: async, serialized messages | JSI: direct calls through C++ |
| Paper renderer | Fabric renderer |
| Native Modules, loaded at startup | TurboModules, loaded on first use |
| Manual types | Codegen |

The New Architecture is the only runtime option since React Native 0.82. **Hermes** is the JavaScript engine that runs your code.

```mermaid
flowchart LR
  JS[JavaScript on Hermes] <--> JSI <--> TM[TurboModules]
  JSI <--> F[Fabric] --> UI[Native views]
```

**Mistakes:** thinking it fixes slow JS code; upgrading without checking library support.

**Interview**
- *Why replace the Bridge?* Every call was async and data had to be serialized.
- *What does Fabric add?* Synchronous layout reads and React concurrent features.

**Remember:** JSI = connection, Fabric = UI, TurboModules = features, Codegen = types.
