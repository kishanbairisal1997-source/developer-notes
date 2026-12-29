# Push Notifications (Firebase)

```mermaid
flowchart LR
  S[Your server] --> F[FCM] --> AN[Android device]
  F --> AP[APNs] --> IO[iPhone]
```

## Setup
1. Create a Firebase project and add both apps.
2. Install `@react-native-firebase/app` and `@react-native-firebase/messaging`.
3. Android: add `google-services.json` and the Google services Gradle plugin.
4. iOS: add `GoogleService-Info.plist`, initialise Firebase in the AppDelegate, enable Push Notifications and Background Modes, upload the APNs key to Firebase.

**iOS note:** React Native Firebase 27+ gets Firebase through Swift Package Manager only and needs dynamic frameworks. Follow its current install guide.

## Permission and token
```ts
import { PermissionsAndroid, Platform } from 'react-native';
import { getMessaging, requestPermission, getToken, onTokenRefresh } from '@react-native-firebase/messaging';

const messaging = getMessaging();
if (Platform.OS === 'ios') await requestPermission(messaging);
else if (Number(Platform.Version) >= 33) {
  await PermissionsAndroid.request(PermissionsAndroid.PERMISSIONS.POST_NOTIFICATIONS);
}
await sendToServer(await getToken(messaging));
onTokenRefresh(messaging, sendToServer);
```

## App states
| State | Handler |
|---|---|
| Foreground | `onMessage` (show your own UI) |
| Background, received | `setBackgroundMessageHandler` in `index.js` |
| Background, tapped | `onNotificationOpenedApp` |
| Quit, tapped | `getInitialNotification` |

```ts
onNotificationOpenedApp(messaging, msg => openFrom(msg?.data));
getInitialNotification(messaging).then(msg => msg && openFrom(msg.data));
```
**Mistakes:** not updating tokens, not deleting them on logout, putting private data in the message, expecting data-only messages to be delivered every time.
