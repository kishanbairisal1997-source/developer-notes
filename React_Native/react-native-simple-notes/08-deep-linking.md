# Deep Linking

| Type | Example | Verified by your domain |
|---|---|---|
| URL scheme | `myapp://product/5` | No |
| Universal Links (iOS) | `https://shop.com/product/5` | Yes, `apple-app-site-association` |
| App Links (Android) | same | Yes, `assetlinks.json` |

```ts
const linking = {
  prefixes: ['myapp://', 'https://shop.com'],
  config: { screens: { Product: 'product/:id' } },
};
// <NavigationContainer linking={linking}>
```
Native setup (intent filters, URL types, associated domains) is also required.

**Test**
```sh
adb shell am start -a android.intent.action.VIEW -d "myapp://product/5"
xcrun simctl openurl booted "myapp://product/5"
```
**Security:** validate parameters, never trust a link to authorise anything, use verified links and PKCE for sign-in.

**Note:** Firebase Dynamic Links has shut down, so do not build on it.
