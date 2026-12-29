# React Native Application Security

## Table of contents
- [Introduction](#1-introduction)
- [Threat model](#2-what-is-mobile-application-security)
- [Secure storage](#3-secure-storage)
- [Authentication and authorization](#4-authentication-and-authorization)
- [HTTPS and certificate pinning](#5-https-and-certificate-pinning)
- [Device integrity](#6-root-and-jailbreak-detection)
- [Common vulnerabilities](#7-common-mobile-vulnerabilities)
- [Production checklist](#8-production-security-checklist)
- [Interview questions](#9-interview-questions)
- [Quick revision](#10-quick-revision-cheat-sheet)

## 1. Introduction

A mobile app is an untrusted client. Users control the device, can inspect network traffic, modify local data, install instrumentation tools, and run old app versions. Security must therefore be enforced by the backend as well as the client.

Think in layers: protect secrets at rest, protect data in transit, validate identity and permissions on the server, minimize sensitive data, and monitor abuse.

## 2. What is mobile application security?

Mobile application security is the practice of protecting app data, identity, communication, and business operations from unauthorized access or manipulation.

Start with a threat model:
- What data is sensitive?
- Who might attack it?
- What can an attacker control?
- What damage could happen?
- Which controls reduce the risk?

Example: a payment app must protect refresh tokens, prevent unauthorized transfers, validate payment state on the server, and avoid trusting a client-side “payment successful” flag.

## 3. Secure storage

### 3.1 Keychain and Android Keystore

- **iOS Keychain** stores small secrets such as refresh tokens using OS-managed protection.
- **Android Keystore** protects cryptographic keys. Keys can be hardware-backed on supported devices. An app commonly encrypts a secret using a key whose material is not directly exportable.
- A secure-storage library provides a cross-platform API, but verify its implementation, maintenance, threat model, and configuration.

Do not store access tokens, passwords, private keys, or payment credentials in plain AsyncStorage, SQLite, logs, or source code. AsyncStorage is persistent app storage, not a secret vault.

Illustrative API (library-specific; check the chosen package documentation):

```ts
// Pseudocode: adapt to a maintained secure-storage package.
await SecureStore.setItemAsync('refreshToken', refreshToken);
const token = await SecureStore.getItemAsync('refreshToken');
await SecureStore.deleteItemAsync('refreshToken');
```

Store only what is necessary. Consider device passcode/biometric requirements, backup behavior, key invalidation, and what happens after reinstall.

## 4. Authentication and authorization

**Authentication** answers “Who are you?”  
**Authorization** answers “What are you allowed to do?”

A common mobile flow:
1. User authenticates with the identity provider/backend.
2. Backend validates credentials and issues short-lived access token plus longer-lived refresh token.
3. App keeps access token in memory where practical and stores refresh token in secure storage.
4. API requests send the access token over HTTPS.
5. On expiry, app attempts a controlled refresh.
6. On refresh failure or revocation, app clears session and requires sign-in.

```mermaid
sequenceDiagram
  participant App
  participant API
  App->>API: Sign in credentials over HTTPS
  API-->>App: Access token + refresh token
  App->>API: Request with access token
  API-->>App: 401 expired
  App->>API: Refresh token
  API-->>App: New token pair
  App->>API: Retry original request once
```

Example Axios interceptor concept:

```ts
api.interceptors.request.use(async config => {
  const token = authStore.getAccessToken(); // memory-backed state
  if (token) config.headers.Authorization = `Bearer ${token}`;
  return config;
});
```

Refresh logic needs a single-flight lock so ten simultaneous 401 responses do not trigger ten refresh calls. Retry at most once; avoid infinite loops. Server-side authorization must validate user, role, resource ownership, and transaction limits on every protected operation.

## 5. HTTPS and certificate pinning

### HTTPS

HTTPS uses TLS to provide confidentiality, integrity, and server authentication. Always use HTTPS for production APIs. Do not disable certificate validation to “fix” a development certificate problem.

### SSL/TLS certificate pinning

Pinning adds an app-level expectation about the server's certificate or public key. It can reduce risk from certain compromised certificate authorities or hostile networks, but it adds operational risk.

Safer operational guidance:
- Prefer public-key/SPKI pinning where supported by a well-maintained networking stack.
- Include backup pins and a tested rotation plan.
- Pin the correct production hosts, not every arbitrary third-party host.
- Test certificate renewal, CDN changes, staging, and emergency recovery.
- Never ship a “trust all certificates” implementation.
- Understand that pinning is not a substitute for TLS validation or server authorization.

Avoid copying a brittle custom `TrustManager` or URLSession delegate from an old blog. Implement pinning through a maintained library or native networking configuration appropriate to your exact RN version and HTTP client. Test both Android and iOS release builds.

## 6. Root and jailbreak detection

Root/jailbreak checks look for indicators such as unusual filesystem paths, writable protected locations, suspicious binaries, or compromised OS state. These signals are imperfect and can be bypassed.

Use them as **risk signals**, not absolute proof. Combine with server-side fraud controls, device attestation where available, anomaly detection, and step-up authentication for high-risk actions. Avoid blocking legitimate users solely because one heuristic triggers.

## 7. Common mobile vulnerabilities

| Risk | Example | Mitigation |
|---|---|---|
| Insecure storage | Token in AsyncStorage | Keychain/Keystore-backed storage |
| Broken authorization | Client hides admin button only | Enforce permissions on server |
| Weak transport | HTTP API | TLS and valid certificate checks |
| Sensitive logs | Token printed in console | Redaction and release log review |
| Hardcoded secrets | API private key in JS bundle | Keep secrets server-side |
| WebView injection | Untrusted HTML/JS | Restrict origins, disable unsafe bridges |
| Deep-link abuse | Trusting arbitrary callback URL | Validate scheme, host, state, nonce |
| Replay | Reusing a sensitive request | Server nonces/idempotency and expiry |
| Backup leakage | Secret included in backup | Review backup and storage policy |
| Dependency risk | Abandoned native package | Audit, pin, update, scan dependencies |

## 8. Production security checklist

- Use a threat model and classify data.
- Store refresh tokens and private material in OS-backed secure storage.
- Keep access tokens short-lived; rotate and revoke refresh tokens server-side.
- Validate authorization on every API request.
- Use TLS; consider pinning only with rotation and recovery plans.
- Do not log credentials, tokens, personal data, or payment data.
- Validate deep links and notification payloads as untrusted input.
- Apply rate limits, idempotency, and fraud detection on backend operations.
- Keep dependencies updated and review native permissions.
- Use obfuscation only as a defense-in-depth measure, never as the primary security boundary.

## 9. Interview questions

**Q1. Why is AsyncStorage not suitable for access tokens?**  
It is general persistent key-value storage and does not provide the same OS-backed secret protection as Keychain or Keystore. A rooted or instrumented device may expose app data. Use secure storage for secrets and keep authorization enforcement on the server.

**Q2. Is SSL pinning mandatory?**  
Not universally. It can improve resistance to certain man-in-the-middle scenarios, but certificate rotation and incident recovery become more complex. Use it when the threat model justifies it and the team can operate backup pins safely.

**Q3. Can root detection guarantee a device is safe?**  
No. Detection is heuristic and can be bypassed. It should feed risk-based controls, not replace server-side authorization or secure protocol design.

**Q4. Where should authorization live?**  
The server must make the final decision because the client can be modified. Client-side checks improve UX but are never a security boundary.

## 10. Quick revision cheat sheet

- Authentication = identity; authorization = permission.
- Keychain = iOS secret storage; Keystore = Android key protection.
- AsyncStorage is not a vault.
- HTTPS protects data in transit.
- Pinning needs backup pins and rotation strategy.
- Root detection is a signal, not a guarantee.
- Never trust client-side payment or role flags.
- Never log tokens or credentials.
