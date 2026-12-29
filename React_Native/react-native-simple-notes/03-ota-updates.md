# OTA Updates

**What:** ship new JavaScript and assets without a store release. Native code changes need a store build.

```mermaid
flowchart LR
  P[Publish] --> S[Update server] --> A[App checks] --> D[Download] --> R[Apply on restart]
```

**EAS Update**
```sh
eas update --channel production --message "Fix cart total"
```
The `runtimeVersion` setting makes sure an update only reaches compatible native builds.

**CodePush:** Microsoft's App Center, which hosted it, was retired on 31 March 2025. A self-hosted server is the remaining CodePush route. For new apps, prefer EAS Update or another maintained service.

**Rollback:** republish a previous good update, roll out in stages and watch crash rates.

**Limits:** no new native modules or permissions, and store policies still apply.

**Interview:** *What breaks if JS expects a missing native module?* The app can crash, which is why runtime versions matter.
