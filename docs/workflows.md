# Workflows · Mobile App Development Framework

## Primary flow

1. Save draft and pending operation.
2. Retry with stable ID after reconnect.
3. Apply or show conflict.
4. Confirm and retire local queue entry.

### Business process

```mermaid
flowchart TD
    S0["Save draft and pending operation"] --> S1
    S1["Retry with stable ID after reconnect"] --> S2
    S2["Apply or show conflict"] --> S3
    S3["Confirm and retire local queue entry"]
```

### Request and retry

```mermaid
sequenceDiagram
    actor U as Mobile User
    participant A as Sync API
    participant S as Versioned resource store
    U->>A: POST /v1/sync-operations
    A->>S: Check scope, key and current state
    alt First valid write
        S-->>A: Commit and return QUEUED
    else Same key and payload
        S-->>A: Return recorded result
    else Version or payload conflict
        S-->>A: Reject update
    end
    A-->>U: Record, replay or conflict
```

### Domain lifecycle

```mermaid
stateDiagram-v2
    [*] --> LocalDraft
    LocalDraft --> Queued
    Queued --> Sending
    Sending --> Applied
    Sending --> Conflict
    Sending --> Queued
```

A network indication cannot imply a successful write. The client marks Applied only after reading a matching server receipt.
