# Reading lifecycle

Every reading the Edge Service receives is stored in the `soil_readings` table with one of four statuses (`SyncStatus` in `monitoring/domain/entities.py`).

| Status | Meaning | Sent to the platform? |
|---|---|---|
| `PENDING` | Validated and compensated, waiting to reach the platform. | Yes, as soon as possible |
| `SYNCHRONIZED` | Confirmed by the platform (keeps `platform_batch_id`). | Already sent |
| `DISCARDED` | Out of range, rejected by the platform or given up after too many server errors. | Never |
| `UNCOMPENSATED` | Arrived without temperature: the raw value is kept locally. | Never |

`status_reason` stores why a reading was discarded or why its last sending attempt failed.

## States

```mermaid
stateDiagram-v2
    [*] --> DISCARDED: out of range or future capturedAt, HTTP 422
    [*] --> UNCOMPENSATED: no temperature
    [*] --> PENDING: valid and compensated to 25 °C
    PENDING --> SYNCHRONIZED: platform answers 2xx
    PENDING --> DISCARDED: platform answers 400
    PENDING --> PENDING: no network, 401, 404 or 5xx
    PENDING --> DISCARDED: server errors reach MAX_SERVER_ERRORS
    SYNCHRONIZED --> [*]
    DISCARDED --> [*]
    UNCOMPENSATED --> [*]
```

- A `5xx` answer adds one to `server_errors`. `401` and `404` (for example, a device not yet linked to a plot in the platform) keep the reading pending without counting as server errors.
- When `server_errors` reaches `MAX_SERVER_ERRORS` (default 5), the reading becomes `DISCARDED` and `" (gave up)"` is appended to its reason.

## Capture with connectivity

The device sends a reading and the gateway forwards it right away.

```mermaid
sequenceDiagram
    participant D as Embedded Application
    participant API as monitoring_api
    participant Auth as AuthApplicationService
    participant C as CaptureReadingCommandHandler
    participant R as PeeweeSoilReadingRepository
    participant S as SynchronizeBufferedReadingsCommandHandler
    participant P as PlatformSyncClient
    participant B as RESTful API

    D->>API: POST /api/v1/soil-readings with X-API-Key
    API->>Auth: authenticate deviceId and key
    Auth-->>API: Device
    API->>C: handle CaptureReadingCommand
    C->>C: validate range and compensate to 25 °C
    C->>R: save reading as PENDING
    C->>S: handle
    S->>S: ConnectivityMonitor.is_online is true
    S->>R: find_pending, oldest first
    S->>P: submit_batch for the device
    P->>B: POST /api/v1/soil-readings/batches with X-Edge-Api-Key
    B-->>P: 2xx with id, acceptedCount, discardedCount
    P-->>S: ACCEPTED
    S->>R: mark_synchronized
    C-->>API: stored reading
    API-->>D: 201 Created, status SYNCHRONIZED
```

## Capture without connectivity

The reading is kept as `PENDING`. The device still gets `201`.

```mermaid
sequenceDiagram
    participant D as Embedded Application
    participant C as CaptureReadingCommandHandler
    participant R as PeeweeSoilReadingRepository
    participant S as SynchronizeBufferedReadingsCommandHandler
    participant M as ConnectivityMonitor

    D->>C: reading through POST /api/v1/soil-readings
    C->>R: save reading as PENDING
    C->>S: handle
    S->>M: is_online
    M-->>S: false
    S-->>C: report with still_pending
    C-->>D: 201 Created, status PENDING
```

## Retry when the connection comes back

`SyncScheduler` runs a cycle every `SYNC_INTERVAL_SECONDS` (default 30). `POST /api/v1/soil-readings/synchronizations` runs one on demand.

```mermaid
sequenceDiagram
    participant T as SyncScheduler
    participant S as SynchronizeBufferedReadingsCommandHandler
    participant M as ConnectivityMonitor
    participant R as PeeweeSoilReadingRepository
    participant P as PlatformSyncClient
    participant B as RESTful API

    loop every SYNC_INTERVAL_SECONDS
        T->>S: handle
        S->>R: find_pending_platform_device_ids
        S->>M: is_online
        alt platform unreachable
            M-->>S: false
            S-->>T: readings stay PENDING
        else platform reachable
            M-->>S: true
            loop each device, batches of SYNC_BATCH_SIZE
                S->>R: find_pending ordered by captured_at
                S->>P: submit_batch
                P->>B: POST /api/v1/soil-readings/batches
                alt 2xx
                    S->>R: mark_synchronized
                else 400
                    S->>R: mark_discarded
                else 401, 404 or 5xx
                    S->>R: record_failure, skip this device
                else connection error
                    S->>R: record_failure, stop the cycle
                end
            end
            S->>R: discard_exhausted
        end
    end
```

- Only one cycle runs at a time. A lock keeps the request thread and the scheduler from sending the same readings twice.
- A device that keeps failing does not block the others. A connection error stops the whole cycle until the next one.
