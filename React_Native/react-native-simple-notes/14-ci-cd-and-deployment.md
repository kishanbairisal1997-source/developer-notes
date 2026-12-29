# CI/CD and Deployment

```mermaid
flowchart LR
  PR --> L[Lint and types] --> T[Tests] --> B[Build] --> Q[Internal testing] --> S[Store]
```
```yaml
name: checks
on: pull_request
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: npm }
      - run: npm ci
      - run: npx tsc --noEmit
      - run: npm run lint
      - run: npm test -- --ci
```
- **Android:** signed AAB to Play Console. **iOS:** archive on macOS, then TestFlight.
- Tools: Fastlane or EAS Build.
- Keep signing keys in CI secrets, never in Git.
- Increase build numbers, roll out in stages, monitor crashes.
