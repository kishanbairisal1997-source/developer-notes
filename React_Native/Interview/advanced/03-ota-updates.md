# Over-the-Air (OTA) Updates in React Native

## 1. Introduction

OTA updates let a team deliver compatible JavaScript bundle and asset changes without waiting for users to install a new store binary. They are useful for fixing JS bugs, adjusting UI, and shipping content changes quickly.

OTA is not a way to bypass app-store review rules or replace native binary updates.

## 2. What is an OTA update?

A native app binary contains platform code, native dependencies, app configuration, and an embedded JS bundle. An OTA system downloads a new JS bundle/assets and selects it at runtime if it is compatible with the installed binary.

```mermaid
flowchart TD
  A[Developer changes JS and assets] --> B[Build update bundle]
  B --> C[Publish to update service]
  D[Installed app starts] --> E[Check update manifest]
  E --> F{Platform + runtime compatible?}
  F -->|Yes| G[Download and verify assets]
  G --> H[Apply on configured launch/reload]
  F -->|No| I[Keep current embedded/compatible update]
```

## 3. What can and cannot be updated?

Usually suitable:
- JavaScript and TypeScript application logic after bundling.
- Compatible images, fonts, and other bundled assets.
- UI copy and layout behavior.

Requires a new native build:
- Adding or changing native modules.
- Updating native SDKs or permissions.
- Changing native app identifiers, entitlements, manifest/Info.plist settings.
- Changing native code, app extensions, or binary capabilities.
- Any JS update that calls a native API absent from the installed binary.

Always follow Apple App Store and Google Play policies. OTA should update app behavior within the approved app, not download executable native code or fundamentally transform the app.

## 4. Expo EAS Update

EAS Update is Expo's hosted update service and can be used with Expo projects and existing React Native projects configured with `expo-updates`.

Typical setup flow:
1. Install/configure `expo-updates` using the current Expo documentation.
2. Configure update URL, channel, and runtime version.
3. Create a development or preview build.
4. Publish an update to the intended branch/channel.
5. Test on the same native runtime as production.
6. Roll out gradually and monitor errors.

Example app config concept:

```json
{
  "expo": {
    "runtimeVersion": {
      "policy": "appVersion"
    },
    "updates": {
      "checkAutomatically": "ON_LOAD"
    }
  }
}
```

Example publish command:

```bash
eas update --channel production --message "Fix checkout validation"
```

Commands and configuration evolve; use the current EAS Update docs for the installed Expo SDK and EAS CLI.

### Runtime version

A runtime version identifies the native runtime compatibility contract. Updates are selected for compatible platform/runtime combinations. If a native dependency changes, create a new binary and ensure its runtime version changes appropriately.

A fingerprint policy can derive compatibility from project inputs; appVersion is simpler but requires disciplined version increments. Choose one policy and document the release rule.

## 5. CodePush status

Microsoft retired Visual Studio App Center, including its CodePush service, on **March 31, 2025**. Microsoft's React Native CodePush repository was archived in 2025, and its README warns that the legacy plugin does not support the New Architecture. Treat the original Microsoft-hosted CodePush service and SDK as retired, not as a current default for new projects.

A self-hosted or third-party CodePush-compatible service may exist, but it is a separate operational choice. Evaluate maintenance, security updates, New Architecture support, signing, compliance, and long-term ownership before adopting it.

## 6. Rollback and release safety

A robust release process includes:
- Staging channel and production channel.
- Preview build using production-like native runtime.
- Small rollout percentage first.
- Crash/error monitoring.
- Ability to republish a known-good update or roll back to embedded update.
- Clear incident owner and communication plan.

EAS supports rollback to a previously published update and rollback to the update embedded in the build. Automatic error recovery can also revert after certain startup failures. Do not rely on automatic rollback as your only recovery strategy.

## 7. Security considerations

- Sign and verify update manifests/bundles according to the platform's supported update mechanism.
- Protect publishing credentials in CI secrets.
- Restrict who can publish to production.
- Separate staging and production channels.
- Do not put server secrets in a JS bundle.
- Treat update payloads as production software: review, test, monitor, and audit them.

## 8. Common mistakes

- Publishing JS that calls a native module absent from the installed app.
- Forgetting to increment/change runtime compatibility after native changes.
- Testing only on simulators or Expo Go when production uses a custom native build.
- Publishing directly to 100% of users.
- Assuming OTA can change native permissions or SDKs.
- Keeping retired CodePush instructions in a modern onboarding guide.

## 9. Interview questions

**Q1. Explain the difference between OTA and a store release.**  
An OTA release replaces compatible JS/assets within an already installed native runtime. A store release replaces the binary and can include native code, permissions, SDKs, and configuration changes.

**Q2. What is runtimeVersion?**  
It is a compatibility identifier that prevents an update from being delivered to a binary with an incompatible native runtime. It must change when the native contract changes.

**Q3. What is your rollback strategy?**  
Use staged rollout, crash monitoring, and a tested ability to republish the last known-good update or revert to the embedded update. For a native defect, publish a new store binary; OTA cannot repair missing or broken native code.

## 10. Quick revision cheat sheet

- OTA = compatible JS/assets, not native binary changes.
- Native dependency/permission change → new build.
- EAS Update uses platform + runtime compatibility.
- Stage, test, roll out gradually, monitor, rollback.
- Microsoft App Center CodePush retired March 31, 2025.
- Never expose CI publishing tokens or backend secrets.
