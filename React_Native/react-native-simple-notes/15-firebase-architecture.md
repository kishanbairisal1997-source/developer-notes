# Firebase Architecture in React Native

```mermaid
flowchart TD
  UI[Screens] --> H[Hooks] --> S[Service layer] --> SDK[React Native Firebase]
  SDK --> A[Auth]
  SDK --> F[Firestore]
  SDK --> ST[Storage]
  SDK --> M[Messaging]
  SDK --> C[Crashlytics / Analytics]
  CF[Cloud Functions] --> F
  CF --> M
```

## Folder structure
```
src/
  services/firebase/  auth.ts, firestore.ts, messaging.ts
  features/           auth/, cart/
  hooks/              useAuth.ts
```
Screens call services, not Firebase directly, so testing and replacement are easier.

## Example
```ts
import { getAuth, onAuthStateChanged, type User } from '@react-native-firebase/auth';

export function useAuth() {
  const [user, setUser] = useState<User | null>(null);
  const [ready, setReady] = useState(false);
  useEffect(() => onAuthStateChanged(getAuth(), u => { setUser(u); setReady(true); }), []);
  return { user, ready };
}
```

## Security rules
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```
The config files identify your project; **rules** and App Check protect it. Never put a service account key in the app.

**Use the modular API** (`getAuth()`), not the old `auth()` style. Paginate queries and unsubscribe listeners to control cost.
