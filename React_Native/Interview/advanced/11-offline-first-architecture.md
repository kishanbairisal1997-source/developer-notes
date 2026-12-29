# Offline-First Architecture and SQLite

## 1. Introduction

Offline-first means the app remains useful when the network is unavailable or unreliable. It is more than caching: the app needs a clear source of truth, write queue, synchronization strategy, conflict policy, and recovery behavior.

## 2. Core model

A common architecture:
- UI reads from local database.
- User changes are committed locally first.
- A pending operation is stored in an outbox.
- A sync worker sends pending operations.
- Server response updates local state and sync metadata.

```mermaid
flowchart TD
  UI[React Native UI] <--> DB[(SQLite local database)]
  DB --> Q[Outbox / pending operations]
  Q --> S[Sync coordinator]
  S <--> API[Backend API]
  API --> S
  S --> DB
```

## 3. Why SQLite?

SQLite is a relational database embedded in the app. It supports transactions, indexes, constraints, and structured queries. It is suitable for offline records, drafts, downloaded metadata, and queued operations.

Choose a maintained RN SQLite library compatible with your architecture and app version. Review transaction behavior, migration support, encryption requirements, threading, and release-build compatibility.

## 4. Data model example

```sql
CREATE TABLE orders (
  id TEXT PRIMARY KEY,
  status TEXT NOT NULL,
  updated_at TEXT NOT NULL,
  sync_state TEXT NOT NULL
);

CREATE TABLE outbox (
  operation_id TEXT PRIMARY KEY,
  entity_id TEXT NOT NULL,
  operation_type TEXT NOT NULL,
  payload TEXT NOT NULL,
  created_at TEXT NOT NULL,
  retry_count INTEGER NOT NULL DEFAULT 0
);
```

Use migrations and indexes based on query patterns. Never build SQL by concatenating untrusted user input; use parameterized queries.

## 5. Write flow

1. Validate user input locally.
2. Begin a transaction.
3. Update local entity.
4. Insert an outbox operation with a unique ID.
5. Commit transaction.
6. UI immediately reflects the local change.
7. Sync coordinator sends operation with idempotency key.
8. Server confirms or returns a conflict.
9. Update local sync state and remove/mark outbox item.

## 6. Conflict resolution

Common strategies:
- Last-write-wins using server timestamps (simple but can discard user changes).
- Field-level merge.
- Version/ETag optimistic concurrency.
- Domain-specific resolution (best for money, inventory, bookings).

For payments and financial operations, do not blindly retry a non-idempotent operation. Use server-issued idempotency keys and reconcile status with the backend.

## 7. Retry strategy

Use exponential backoff with jitter, maximum retry limits, and connectivity-aware scheduling. Connectivity state is only a hint; a “connected” network may still have no internet or a broken API.

## 8. Security

- Encrypt sensitive local data where required by the threat model.
- Keep encryption keys in Keychain/Keystore-backed storage.
- Minimize cached personal data.
- Apply logout cleanup and account partitioning.
- Use parameterized SQL.
- Do not treat local role or payment state as authoritative.

## 9. Common mistakes

- Treating AsyncStorage as a relational offline database.
- Retrying writes without idempotency.
- Using device time as the only conflict authority.
- Failing to version schema migrations.
- Syncing the same operation twice.
- Losing queued writes on logout without a policy.
- Assuming network connectivity guarantees API reachability.

## 10. Interview questions

**Q1. What is the outbox pattern?**  
The app commits a local data change and a pending operation in the same database transaction. A worker later delivers the operation to the server. This avoids the inconsistency where the UI shows a change but the app crashes before recording that it needs synchronization.

**Q2. How do you handle conflicts?**  
Choose a policy based on domain semantics. Use versions/ETags to detect stale writes, then merge or ask the user. For financial actions, reconcile with the server and use idempotency rather than guessing.

**Q3. Is Redux a replacement for SQLite?**  
No. Redux is in-memory application state. SQLite is durable local storage with transactions and queries. They can complement each other.

## 11. Quick revision cheat sheet

- Offline-first = local source of truth + sync.
- Use SQLite for structured durable data.
- Outbox records pending writes.
- Use transactions and schema migrations.
- Retry with backoff and jitter.
- Use idempotency keys for writes.
- Conflict policy must match business rules.
