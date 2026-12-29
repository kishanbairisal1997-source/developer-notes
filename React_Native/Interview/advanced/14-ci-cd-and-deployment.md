# React Native CI/CD and Deployment

## 1. Introduction

CI/CD automates quality checks, native builds, signing, distribution, and release promotion. Mobile CI is more complex than web CI because Android and iOS binaries need platform toolchains, certificates, provisioning, and store-specific metadata.

## 2. Pipeline overview

```mermaid
flowchart TD
  A[Pull request] --> B[Install locked dependencies]
  B --> C[Lint + TypeScript]
  C --> D[Unit + component tests]
  D --> E[Native build]
  E --> F[Smoke / E2E tests]
  F --> G[Artifact signing]
  G --> H[Internal distribution]
  H --> I[Approval + staged rollout]
  I --> J[Store release]
  J --> K[Monitor crashes and adoption]
```

## 3. CI stages

1. Checkout exact commit.
2. Install dependencies using lockfile (`npm ci`, or equivalent).
3. Cache package manager and Gradle/CocoaPods artifacts safely.
4. Run formatting, lint, and TypeScript checks.
5. Run tests and coverage thresholds.
6. Build Android and iOS.
7. Sign artifacts using protected secrets.
8. Upload to internal testing or TestFlight.
9. Promote after QA/approval.
10. Monitor crash-free sessions and release health.

## 4. Secrets and signing

- Store keystores, passwords, certificates, provisioning profiles, and API credentials in CI secret storage.
- Never commit signing files or credentials.
- Restrict access to production publishing.
- Rotate credentials and document ownership.
- Separate development, staging, and production environments.
- Avoid printing secrets in build logs.

## 5. Versioning

Keep app version, Android versionCode, iOS build number, OTA runtime version, and release channel concepts distinct. Define a repeatable versioning policy and ensure each store upload has a unique build number.

## 6. Example commands

```bash
# Quality checks
npm ci
npm run lint
npm run typecheck
npm test -- --runInBand

# Android release build (project-specific Gradle task)
cd android && ./gradlew bundleRelease

# iOS archive (usually run on macOS CI with Xcode)
xcodebuild -workspace ios/MyApp.xcworkspace \
  -scheme MyApp -configuration Release archive
```

Actual workspace, scheme, signing, and build tasks depend on the project.

## 7. Release strategy

- Internal development builds for developers.
- QA/preview distribution for testing.
- Staged store rollout where supported.
- OTA channels only for compatible JS updates.
- Monitor crashes, ANRs, startup, API failures, and adoption.
- Define rollback and hotfix decision paths.

## 8. Common mistakes

- Building from an uncommitted or unpinned dependency state.
- Reusing iOS build numbers.
- Exposing signing secrets in logs.
- Testing only debug builds.
- Publishing OTA updates without runtime compatibility checks.
- No staged rollout or crash monitoring.
- Treating a successful CI build as proof of app quality.

## 9. Interview questions

**Q1. What belongs in a React Native CI pipeline?**  
Dependency installation, lint/type checks, unit/component tests, native Android/iOS builds, artifact signing, internal distribution, E2E/smoke tests, and release gates.

**Q2. How do you protect signing credentials?**  
Store them in protected CI secret storage, restrict access, avoid logs/artifacts containing secrets, rotate credentials, and separate environments.

**Q3. How do you roll back a mobile release?**  
For OTA-compatible JS defects, publish a known-good compatible update or rollback. For native defects, halt staged rollout where possible and submit a corrected binary; store releases cannot always be instantly removed from every device.

## 10. Quick revision cheat sheet

- CI validates every change.
- CD builds and distributes repeatable artifacts.
- Lock dependencies.
- Keep signing credentials out of Git.
- Test release builds.
- Separate store binary releases from OTA updates.
- Stage rollout and monitor production health.
