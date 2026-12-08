# Database Design · Mobile App Development Framework

## Reference relational model


```mermaid
erDiagram
    SYNC_OPERATION ||--o{ RESOURCE_REVISION : relates_to
    SYNC_OPERATION ||--o{ DEVICE_SESSION : relates_to
    SYNC_OPERATION ||--o{ SYNC_RECEIPT : relates_to
    SYNC_OPERATION {
        uuid id PK
        string account_id
        string resource_id
        string device_id
        string operation_key
    }
    RESOURCE_REVISION {
        uuid id PK
        string sync_operation_id
        string resource_id
        int base_version
        int server_version
    }
    DEVICE_SESSION {
        uuid id PK
        string sync_operation_id
        string account_id
        string issued_at
        string revoked_at
    }
    SYNC_RECEIPT {
        uuid id PK
        string sync_operation_id
        string result_state
        int result_version
        string confirmed_at
    }
```

| Table | Primary key | Domain fields |
| --- | --- | --- |
| `sync_operation` | `id` | account_id, resource_id, device_id, operation_key |
| `resource_revision` | `id` | sync_operation_id, resource_id, base_version, server_version |
| `device_session` | `id` | sync_operation_id, account_id, issued_at, revoked_at |
| `sync_receipt` | `id` | sync_operation_id, result_state, result_version, confirmed_at |

**Constraints and indexes:** unique account/device/operation key; compare resource version on apply; user-scoped queue and receipt lookup. Persist operation IDs across process restarts. After token refresh, bind operations to the original account and resource. Store minimal data locally and wipe scoped caches on sign-out under an explicit retention policy.

Use a stable primary key for each row and foreign keys for the modeled parent relationships. Materialize foreign key columns from the child reference fields where the business association is direct. Canonical rule, period, device and deployment metadata may be independently owned in a full model. Prevent cross-tenant foreign references with scope-aware keys or equivalent constraints. Use staged additive migrations, backfill fixtures, validate constraints and deploy readers before removing any legacy fields.
