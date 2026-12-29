# Offline-first Architecture

**Idea:** the UI reads from local data; syncing happens in the background.

```mermaid
flowchart LR
  UI <--> DB[(Local DB)]
  DB --> Q[Outbox queue] --> API
  API --> DB
```
- **Storage:** SQLite for relational data, MMKV for small key values.
- **Outbox:** save each change with a unique ID and retry it.
- **Idempotency:** the server ignores a repeated ID.
- **Conflicts:** last write wins, server wins, or merge. Choose per feature.
- **Network status:** `@react-native-community/netinfo`.

```sql
CREATE TABLE outbox (id TEXT PRIMARY KEY, type TEXT, payload TEXT, tries INTEGER DEFAULT 0);
```
**Mistake:** treating "connected to Wi-Fi" as "server reachable". Background tasks are not guaranteed to run on time.
