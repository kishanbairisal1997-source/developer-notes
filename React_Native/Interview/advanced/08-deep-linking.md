# Deep Linking in React Native

## 1. Introduction

Deep linking opens a specific location in an app from a URL. Examples include opening an order detail from an email, a shared product page, a password-reset flow, or a notification.

## 2. Link types

- **Custom URL scheme:** `myapp://orders/123`. Easy to configure, but another app may claim the same scheme.
- **Universal Links (iOS):** verified HTTPS links associated with an app through an Apple App Site Association file.
- **Android App Links:** verified HTTPS links associated with an Android app through `assetlinks.json`.

Prefer verified HTTPS links for public links because they can fall back to the website and establish domain ownership.

## 3. Flow

```mermaid
flowchart TD
  A[User taps URL] --> B{App installed?}
  B -->|Yes| C[OS verifies domain / routes URL]
  C --> D[React Native Linking]
  D --> E[Parse route + params]
  E --> F{Authenticated?}
  F -->|Yes| G[Fetch protected resource]
  F -->|No| H[Sign in then resume safe destination]
  B -->|No| I[Website / store fallback]
```

## 4. iOS setup concepts

1. Enable Associated Domains capability.
2. Add the `applinks:example.com` domain entitlement.
3. Host a valid `apple-app-site-association` file at the required domain path.
4. Configure app URL handling and test on a physical device.
5. Ensure redirects and CDN configuration do not break file retrieval.

## 5. Android setup concepts

1. Add an intent filter for the HTTPS host and paths.
2. Set `android:autoVerify="true"` for verified App Links.
3. Host `/.well-known/assetlinks.json` with the correct package and signing certificate fingerprint.
4. Test verification and path matching on supported Android versions.

Illustrative manifest shape:

```xml
<intent-filter android:autoVerify="true">
  <action android:name="android.intent.action.VIEW" />
  <category android:name="android.intent.category.DEFAULT" />
  <category android:name="android.intent.category.BROWSABLE" />
  <data android:scheme="https" android:host="example.com" />
</intent-filter>
```

## 6. React Navigation integration

React Navigation supports a `linking` configuration. Define prefixes and a mapping from URL paths to screens. Keep path parameters validated and typed.

```tsx
const linking = {
  prefixes: ['https://example.com', 'myapp://'],
  config: {
    screens: {
      Home: '',
      OrderDetails: 'orders/:orderId',
      ProductDetails: 'products/:productId',
    },
  },
};
```

Pass the configuration to `NavigationContainer`. Confirm the configuration syntax against your installed React Navigation version.

## 7. Authentication links

Password reset, email verification, and magic-link flows are security-sensitive:
- Use short-lived, single-use tokens.
- Validate state/nonce and expected issuer/audience where relevant.
- Do not accept arbitrary redirect URLs.
- Avoid logging query tokens.
- Exchange the link token with the backend and clear it from navigation state.
- If the user is signed out, preserve only a validated pending action.

Never trust a deep-link parameter as proof that a user owns an order or account. Fetch it through the normal authenticated API.

## 8. Deep links from notifications

Use the same route resolver for web links and push notification intents. This avoids maintaining two inconsistent navigation systems. A notification payload should identify a safe destination; the app should validate it and fetch current server state.

## 9. Testing

Examples:

```bash
# Android
adb shell am start -W -a android.intent.action.VIEW \
  -d "https://example.com/orders/123" com.example.app

# iOS Simulator (where supported)
xcrun simctl openurl booted "myapp://orders/123"
```

Also test:
- App installed and not installed.
- Cold start and already-running app.
- Signed in and signed out.
- Invalid, expired, malformed, and duplicate links.
- Redirects, uppercase paths, encoded characters, and unknown routes.
- Both debug and release signing configurations.

## 10. Common mistakes

- Using a custom scheme as if it were domain-verified.
- Forgetting the iOS association file or Android asset links file.
- Assuming the navigation container is ready immediately.
- Trusting query parameters for authorization.
- Losing the destination during sign-in.
- Logging magic-link tokens.
- Not testing the actual release signing certificate.

## 11. Interview questions

**Q1. Universal Links vs custom URL schemes?**  
Universal Links use verified HTTPS domain association and can fall back to web. Custom schemes are easier but are not uniquely owned by one app and can be claimed by another app.

**Q2. How do you protect a password-reset deep link?**  
Use short-lived single-use tokens, validate server-side, avoid logging the token, restrict redirect destinations, and clear sensitive values after exchange.

**Q3. How do push notifications and deep linking work together?**  
A push carries a validated route intent or resource identifier. When tapped, the app resolves it through the same linking/navigation layer, waits for navigation readiness, checks authentication, then fetches protected data.

## 12. Quick revision cheat sheet

- Custom scheme: `myapp://`.
- iOS Universal Links: Associated Domains + AASA.
- Android App Links: verified intent filter + assetlinks.json.
- React Navigation maps paths to screens.
- Validate all parameters.
- Never treat a link as authorization.
- Test cold start, warm start, release builds, and signed-out flow.
