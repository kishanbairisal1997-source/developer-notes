# Testing and Debugging React Native Applications

## 1. Introduction

Testing protects behavior as the codebase grows. Debugging identifies the cause of a failure rather than hiding symptoms. A production-quality test strategy combines fast unit tests, component tests, integration tests, end-to-end flows, and native diagnostics.

## 2. Testing pyramid

```mermaid
flowchart TD
  E[E2E: critical user journeys] --> I[Integration: features + API boundaries]
  I --> C[Component: user interaction and rendering]
  C --> U[Unit: pure logic and utilities]
```

Use many fast unit tests, a meaningful component/integration suite, and a smaller set of high-value end-to-end tests.

## 3. Unit tests

Test pure functions and business rules.

```ts
export function calculateTotal(price: number, quantity: number) {
  if (price < 0 || quantity < 0) throw new Error('Invalid input');
  return price * quantity;
}
```

```ts
import {calculateTotal} from './calculateTotal';

test('calculates line total', () => {
  expect(calculateTotal(12, 3)).toBe(36);
});
```

## 4. Component tests

Use React Native Testing Library to test observable behavior rather than implementation details.

```tsx
render(<LoginButton onPress={onPress} />);
fireEvent.press(screen.getByRole('button', {name: 'Sign in'}));
expect(onPress).toHaveBeenCalled();
```

Keep accessibility labels and roles meaningful; they improve both usability and testability.

## 5. Integration and E2E

Integration tests validate boundaries such as API client + state + component behavior. E2E tools such as Detox or Maestro can exercise app flows on a simulator/device. Confirm current compatibility with your React Native version and CI environment.

Critical E2E journeys:
- Sign in and sign out.
- Checkout/payment state reconciliation.
- Deep link opens correct resource.
- Push notification tap navigation.
- Offline edit and later sync.
- Permission denied and recovery.

## 6. Native debugging

Android:
- Android Studio Logcat.
- Gradle build output.
- Android Studio Profiler.
- `adb logcat` and device-specific reproduction.

iOS:
- Xcode console.
- Instruments (Time Profiler, Allocations, Leaks).
- Crash reports and symbolication.
- Provisioning and entitlement inspection.

For JS errors, use source maps and release-equivalent builds. Do not assume a Metro development stack trace matches a minified production crash.

## 7. Test doubles and boundaries

Mock external boundaries (network, clock, storage, native APIs) where appropriate. Avoid mocking every internal function; excessive mocking can make tests pass while real integration is broken.

## 8. Common mistakes

- Testing implementation details rather than behavior.
- Running only unit tests and never exercising native integration.
- Ignoring permission-denied states.
- Depending on real production APIs in unit tests.
- Not testing release builds.
- Forgetting source maps and symbol files for crash analysis.
- Flaky tests caused by arbitrary sleeps rather than waiting for conditions.

## 9. Interview questions

**Q1. What is your testing strategy for a React Native feature?**  
I test pure validation and business logic at unit level, user-visible interactions with component tests, API/state boundaries with integration tests, and a small number of critical end-to-end journeys on both platforms.

**Q2. Why can a test pass while production fails?**  
The test may mock native behavior, omit release configuration, use different permissions, or not exercise platform-specific lifecycle and signing. Validate critical paths in release-like native builds.

**Q3. How do you debug a crash that occurs only in production?**  
Collect exact app version, OS/device, breadcrumbs, native crash report, symbol files, and source maps. Reproduce with matching release configuration, isolate recent changes, and compare platform-specific behavior.

## 10. Quick revision cheat sheet

- Unit = pure logic.
- Component = observable UI behavior.
- Integration = boundaries working together.
- E2E = real user journey.
- Test both Android and iOS.
- Include permission, offline, and lifecycle states.
- Keep symbols/source maps for release debugging.
