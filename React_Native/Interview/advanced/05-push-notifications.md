# Push Notifications in React Native

## 1. Introduction

Push notifications let a backend reach a device when the app is not actively open. Common uses include delivery updates, chat messages, appointment reminders, and security alerts.

A push is a delivery mechanism, not a guaranteed real-time transport. Devices can be offline, permissions can be denied, tokens can rotate, and the OS controls presentation.

## 2. How push works

- Android delivery commonly uses Firebase Cloud Messaging (FCM).
- iOS delivery is handled by Apple Push Notification service (APNs).
- A provider or backend sends a message using the platform's push service.
- The device receives it and the operating system may display it or pass data to the app depending on state and payload.

```mermaid
flowchart LR
  A[Your backend] --> B[FCM / APNs]
  B --> C[Device OS]
  C --> D[Notification UI]
  C --> E[App callback when permitted]
  E --> F[Route to relevant screen]
```

## 3. FCM and APNs

**FCM** is Google's messaging infrastructure. Android apps commonly register with FCM and receive a registration token. FCM can also route messages to Apple devices through APNs when configured.

**APNs** is Apple's push service. The app must have the correct push capability, provisioning setup, and APNs authentication credentials configured with the push provider.

Do not confuse:
- Device push token: identifies an app installation endpoint with the push service.
- User ID: identifies a person in your backend.
- Notification ID: identifies a particular message or event.

Store the mapping on the backend and support token refresh and logout/device unlinking.

## 4. Integration plan

The exact library setup changes over time. Choose a maintained library compatible with your React Native version and architecture. Common options include Firebase Messaging integrations and Expo Notifications in Expo-based apps. Do not combine multiple libraries without a clear reason.

### Android checklist
1. Create/configure a Firebase project and Android app with the correct application ID.
2. Add the current Firebase configuration as documented by the selected integration.
3. Configure Gradle plugins and required native setup.
4. Add notification channel configuration for Android 8+.
5. Request `POST_NOTIFICATIONS` runtime permission on Android 13+ where applicable.
6. Register the device token with your backend.
7. Test notification and data payloads on a real device.

### iOS checklist
1. Enable Push Notifications capability in Xcode.
2. Configure the required background mode only if your use case needs it.
3. Configure APNs key/certificate and provider credentials.
4. Configure Firebase/APNs integration if using FCM as provider.
5. Request notification authorization at a meaningful point in UX.
6. Register for remote notifications and send the token to your backend.
7. Test on a physical device; simulator support and behavior vary by OS/toolchain.

## 5. Notification states

| App state | Typical behavior |
|---|---|
| Foreground | App callback receives event; app decides whether to show an in-app banner |
| Background | OS may display notification; background handler may process data within platform limits |
| Quit / terminated | OS may display notification; tapping it launches app and exposes an initial notification/open event |

Exact behavior depends on OS version, payload type, permissions, force-stop state, background execution limits, and library implementation. Never promise that background JavaScript will always run.

## 6. Token registration lifecycle

```mermaid
sequenceDiagram
  participant App
  participant Push as FCM/APNs
  participant API as Your backend
  App->>Push: Register installation
  Push-->>App: Device token
  App->>API: Authenticated token registration
  API->>API: Associate token with user + device
  Push-->>App: Token refresh event
  App->>API: Update token mapping
  App->>API: Logout / unlink device
```

Example conceptual handler:

```ts
async function registerPushToken(token: string) {
  await api.post('/devices/push-token', {
    token,
    platform: Platform.OS,
  });
}
```

Treat token as operational data, not as proof of user identity. Authenticate the registration request and allow token rotation.

## 7. Notification payload and navigation

Keep payloads small and avoid sensitive information. Send an opaque event identifier or route intent; fetch protected details from the API after the user opens the notification.

```json
{
  "type": "order.updated",
  "entityId": "order_123",
  "eventId": "evt_456"
}
```

Validate the payload before navigation. Wait until navigation is ready, resolve authentication state, and then route. A notification tap may arrive before the navigation container is mounted.

Recommended sequence:
1. Capture the notification-open event.
2. Validate its schema and allowlisted type.
3. If signed out, preserve a safe pending destination.
4. Complete authentication.
5. Fetch the resource using normal authorization.
6. Navigate to the appropriate screen.

## 8. Permissions and UX

Ask at a moment when the benefit is clear. Explain what notifications are used for. Support denied permissions gracefully and provide a settings route. Do not repeatedly prompt users who denied permission.

## 9. Common mistakes and best practices

- Assuming push delivery is guaranteed or ordered.
- Treating a push token as a user ID.
- Sending private message contents in lock-screen payloads.
- Ignoring token refresh.
- Registering a token before the user session is ready without reconciling it later.
- Performing long-running work in a background handler.
- Navigating before the app/navigation state is ready.
- Not deduplicating events when both foreground and open handlers fire.

Use backend event IDs for idempotency. Keep notification sending on the server; never embed FCM server credentials in the app.

## 10. Interview questions

**Q1. Explain the end-to-end push flow.**  
The app registers with FCM or APNs and receives an installation token. The authenticated app sends that token to its backend. When an event occurs, the backend authorizes the event and sends a payload through the push provider. The OS handles delivery and presentation; tapping the notification opens the app, which validates the intent and fetches protected data.

**Q2. Why can a notification be delayed or not delivered?**  
The device may be offline, the user may deny permission, the OS may throttle background activity, the token may be stale, the provider may reject the request, or the app may be force-stopped. Push should not be the only source of truth; sync data from the backend when the app opens.

**Q3. What is the difference between a notification and a data message?**  
A notification payload is intended for user-visible presentation by the platform/provider. A data payload carries app-specific key-value data for app handling. Platform behavior differs by state and library; test the exact payload and OS matrix.

## 11. Quick revision cheat sheet

- FCM = Google messaging service; APNs = Apple push service.
- Token belongs to an app installation, not a person.
- Handle token refresh and logout.
- Foreground/background/terminated behavior differs.
- Android 13+ has runtime notification permission.
- Keep payloads minimal; fetch protected content from API.
- Push is best-effort, not guaranteed real-time delivery.
