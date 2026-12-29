# App Security and SSL Pinning

**Rule:** anything inside the app can be extracted. Keep real secrets on the server.

## Secure storage
AsyncStorage is not encrypted. Keep tokens in Keychain (iOS) or Keystore-backed storage (Android).
```ts
import * as Keychain from 'react-native-keychain';
await Keychain.setGenericPassword('auth', refreshToken, { service: 'auth' });
const saved = await Keychain.getGenericPassword({ service: 'auth' });
```

## Auth and tokens
- Authentication: who you are. Authorization: what you may do (checked on the server).
- Short-lived access token, rotating refresh token, clear both on logout.
- For OAuth, use the system browser with PKCE.

## SSL pinning
The app accepts only your known public keys, even if another certificate is trusted by the device.
```ts
import { initializeSslPinning } from 'react-native-ssl-public-key-pinning';
await initializeSslPinning({
  'api.example.com': { publicKeyHashes: ['PRIMARY_HASH=', 'BACKUP_HASH='] },
});
```
Always ship a backup pin, or a certificate change can lock users out.

## Root and jailbreak detection
It can be bypassed. Treat it as a signal. For stronger checks, verify Play Integrity (Android) or App Attest (iOS) on your server.

## Common risks
Secrets in the bundle, tokens in logs, unvalidated deep links, HTTP traffic.

**Interview:** *Is HTTPS enough?* Usually it protects traffic; pinning adds defence against wrongly trusted certificates.
