# Custom Hooks in React Native

## 1. Introduction

Custom hooks let developers extract reusable stateful behavior from components. They are especially useful for API loading, authentication state, permissions, connectivity, form state, and lifecycle subscriptions.

## 2. What is a custom hook?

A custom hook is a JavaScript function whose name starts with `use` and that can call React hooks. It shares logic, not component state instances. Each component calling a hook gets its own hook state unless the hook uses a shared store/context.

## 3. Rules of Hooks

1. Call hooks only at the top level of a React component or another custom hook.
2. Do not call hooks inside loops, conditions, or nested functions.
3. Call hooks in the same order on every render.
4. Use the `use` prefix for custom hooks and follow lint rules.

## 4. API hook example

```tsx
import {useEffect, useState} from 'react';

type User = {id: string; name: string};
type Result<T> = {
  data: T | null;
  loading: boolean;
  error: Error | null;
};

export function useUser(userId: string): Result<User> {
  const [data, setData] = useState<User | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<Error | null>(null);

  useEffect(() => {
    const controller = new AbortController();

    async function load() {
      setLoading(true);
      setError(null);
      try {
        const response = await fetch(
          `https://api.example.com/users/${encodeURIComponent(userId)}`,
          {signal: controller.signal},
        );
        if (!response.ok) throw new Error(`HTTP ${response.status}`);
        setData((await response.json()) as User);
      } catch (err) {
        if (!controller.signal.aborted) {
          setError(err instanceof Error ? err : new Error('Unknown error'));
        }
      } finally {
        if (!controller.signal.aborted) setLoading(false);
      }
    }

    void load();
    return () => controller.abort();
  }, [userId]);

  return {data, loading, error};
}
```

For production apps, prefer a server-state library such as RTK Query or TanStack Query for caching, deduplication, retries, invalidation, and request lifecycle. The example teaches the mechanics.

## 5. Authentication hook

A hook can read an auth context:

```tsx
function useAuth() {
  const value = React.useContext(AuthContext);
  if (!value) throw new Error('useAuth must be used inside AuthProvider');
  return value;
}
```

Keep token persistence, refresh coordination, and server authorization outside UI components. A hook is not a secure storage mechanism.

## 6. Form hook concept

A form hook can manage field values, touched state, validation errors, and submit status. For complex forms, use a maintained form library rather than building a large custom state machine.

```ts
function validateEmail(email: string) {
  if (!email.trim()) return 'Email is required';
  if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) return 'Invalid email';
  return null;
}
```

## 7. Hook vs utility function

| Custom hook | Utility function |
|---|---|
| Can use React hooks | Cannot use React hooks |
| Tied to React render lifecycle | Plain deterministic logic |
| Examples: `useOnlineStatus` | Examples: `formatCurrency` |
| Must follow Rules of Hooks | Can be called from any JS function |

## 8. Real-world examples

- `useNetworkStatus`: subscribe to connectivity changes and clean up listeners.
- `useAppState`: react to foreground/background transitions.
- `useDebouncedValue`: delay a changing value for search.
- `usePermissions`: coordinate permission state and request UX.
- `usePaginatedOrders`: often better implemented with RTK Query infinite queries or a query library.

## 9. Common mistakes and best practices

- Returning a new unstable object/function unnecessarily when it causes downstream work.
- Forgetting to clean up subscriptions, timers, and requests.
- Hiding too much unrelated behavior in one hook.
- Using effects for derived values that can be calculated during render.
- Treating a hook as a global singleton.
- Ignoring stale requests and race conditions.
- Suppressing dependency lint warnings without understanding the closure.

## 10. Interview questions

**Q1. Why do custom hooks start with `use`?**  
The naming convention allows React tooling and lint rules to identify hook usage and enforce the Rules of Hooks.

**Q2. Does a custom hook share state between components?**  
No. Each call has its own hook state. Shared state requires context, an external store, or another shared state mechanism.

**Q3. When would you use RTK Query instead of a custom fetch hook?**  
For server state with caching, request deduplication, invalidation, polling, pagination, and mutation lifecycle. A small custom hook is fine for isolated local behavior.

## 11. Quick revision cheat sheet

- Custom hook = reusable stateful React logic.
- Starts with `use`.
- Same hook order on every render.
- Each call has independent state.
- Clean up listeners, timers, and requests.
- Utility functions do not call hooks.
- Use RTK Query for complex server-state workflows.
