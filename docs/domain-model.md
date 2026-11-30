# Domain model

Classes and tables as they are in the code. Section 4.2.4 of the OsoTerra Project Report describes the Soil Monitoring context, whose edge version lives in `monitoring/`.

## Classes

```mermaid
classDiagram
    direction LR

    class Device {
        <<Entity>>
        +str activation_code
        +int platform_device_id
        +str api_key
        +float calibration_factor
    }
    class AuthService {
        <<Domain Service>>
        +is_valid_key(device, api_key) bool
    }
    class AuthApplicationService {
        <<Application Service>>
        +register_devices(spec) list
        +authenticate(activation_code, api_key) Device
    }
    class DeviceRepository {
        <<Repository>>
        +find_by_code(activation_code) Device
        +save(device)
    }

    class SoilReading {
        <<Entity>>
        +int id
        +str device_code
        +int platform_device_id
        +float raw_conductivity_dsm
        +float compensated_conductivity_dsm
        +float compensation_factor
        +float moisture_percentage
        +float temperature_celsius
        +datetime captured_at
        +SyncStatus status
        +str status_reason
        +int platform_batch_id
        +int server_errors
        +is_compensated() bool
    }
    class SyncStatus {
        <<Enumeration>>
        PENDING
        SYNCHRONIZED
        DISCARDED
        UNCOMPENSATED
    }
    class SensorRange {
        <<Value Object>>
        +float minimum
        +float maximum
        +contains(value) bool
    }
    class CompensationResult {
        <<Value Object>>
        +float raw_value
        +float compensated_value
        +float applied_factor
    }
    class ReadingValidationService {
        <<Domain Service>>
        +SensorRange conductivity_range
        +SensorRange moisture_range
        +SensorRange temperature_range
        +find_violation(conductivity, moisture, temperature, captured_at, now) str
    }
    class TemperatureCompensationService {
        <<Domain Service>>
        +float coefficient
        +compensate(conductivity, temperature, calibration_factor) CompensationResult
    }
    class CaptureReadingCommand {
        <<Command>>
        +Device device
        +float conductivity_dsm
        +float moisture_percentage
        +float temperature_celsius
        +datetime captured_at
    }
    class CaptureReadingCommandHandler {
        <<Command Handler>>
        +handle(command) tuple
    }
    class SynchronizeBufferedReadingsCommandHandler {
        <<Command Handler>>
        +handle() SyncReport
    }
    class SyncReport {
        +bool attempted
        +bool platform_reachable
        +int synchronized
        +int rejected
        +int still_pending
        +int given_up
    }
    class PeeweeSoilReadingRepository {
        <<Repository>>
        +save(reading) tuple
        +find_pending(platform_device_id, limit) list
        +mark_synchronized(ids, batch_id)
        +mark_discarded(ids, reason)
        +record_failure(ids, reason, server_error)
        +discard_exhausted(max_server_errors) int
    }
    class PlatformSyncClient {
        <<Infrastructure Service>>
        +submit_batch(platform_device_id, readings) SubmissionResult
    }
    class SubmissionResult {
        +SubmissionOutcome outcome
        +str detail
        +int platform_batch_id
        +int accepted_count
        +int discarded_count
        +bool server_error
    }
    class SubmissionOutcome {
        <<Enumeration>>
        ACCEPTED
        REJECTED
        RETRY_LATER
        UNREACHABLE
    }
    class ConnectivityMonitor {
        <<Infrastructure Service>>
        +is_online() bool
    }
    class SyncScheduler {
        <<Infrastructure Service>>
        +start()
        +stop()
    }

    AuthApplicationService --> AuthService
    AuthApplicationService --> DeviceRepository
    DeviceRepository --> Device
    SoilReading --> SyncStatus
    ReadingValidationService --> SensorRange
    TemperatureCompensationService --> CompensationResult
    CaptureReadingCommand --> Device
    CaptureReadingCommandHandler --> CaptureReadingCommand
    CaptureReadingCommandHandler --> ReadingValidationService
    CaptureReadingCommandHandler --> TemperatureCompensationService
    CaptureReadingCommandHandler --> PeeweeSoilReadingRepository
    CaptureReadingCommandHandler --> SynchronizeBufferedReadingsCommandHandler
    SynchronizeBufferedReadingsCommandHandler --> PeeweeSoilReadingRepository
    SynchronizeBufferedReadingsCommandHandler --> PlatformSyncClient
    SynchronizeBufferedReadingsCommandHandler --> ConnectivityMonitor
    SynchronizeBufferedReadingsCommandHandler --> SyncReport
    PlatformSyncClient --> SubmissionResult
    SubmissionResult --> SubmissionOutcome
    PeeweeSoilReadingRepository --> SoilReading
    SyncScheduler --> SynchronizeBufferedReadingsCommandHandler
```

| Class | File |
|---|---|
| `Device` | `iam/domain/entities.py` |
| `AuthService`, `parse_device_spec` | `iam/domain/services.py` |
| `AuthApplicationService` | `iam/application/services.py` |
| `DeviceRepository` | `iam/infrastructure/repositories.py` |
| `SoilReading`, `SyncStatus` | `monitoring/domain/entities.py` |
| `SensorRange`, `CompensationResult` | `monitoring/domain/value_objects.py` |
| `ReadingValidationService`, `TemperatureCompensationService` | `monitoring/domain/services.py` |
| `CaptureReadingCommand`, `CaptureReadingCommandHandler`, `SynchronizeBufferedReadingsCommandHandler`, `SyncReport` | `monitoring/application/services.py` |
| `PeeweeSoilReadingRepository` | `monitoring/infrastructure/repositories.py` |
| `PlatformSyncClient`, `SubmissionResult`, `SubmissionOutcome` | `monitoring/infrastructure/platform_sync_client.py` |
| `ConnectivityMonitor` | `monitoring/infrastructure/connectivity_monitor.py` |
| `SyncScheduler` | `monitoring/infrastructure/scheduler.py` |

## Database (Edge Local Database)

SQLite file at `EDGE_DATABASE_PATH` (default `ososense-edge.db`), opened with `journal_mode = wal` and `foreign_keys = 1`. `init_db` (`shared/infrastructure/database.py`) creates both tables on start-up.

```mermaid
erDiagram
    devices {
        varchar activation_code PK "max 40"
        int platform_device_id
        varchar api_key
        float calibration_factor "default 1.0"
    }
    soil_readings {
        int id PK "auto increment"
        varchar device_code "max 40"
        int platform_device_id "unique with captured_at"
        float raw_conductivity_dsm
        float compensated_conductivity_dsm "nullable"
        float compensation_factor "nullable"
        float moisture_percentage
        float temperature_celsius "nullable"
        datetime captured_at "naive UTC, unique with platform_device_id"
        varchar status "max 16, indexed"
        varchar status_reason "nullable"
        int platform_batch_id "nullable"
        int server_errors "default 0"
    }
    devices ||--o{ soil_readings : "captures"
```

- The relation between both tables is logical: `soil_readings.device_code` holds the `activation_code`, but there is no foreign key.
- The unique index on `(platform_device_id, captured_at)` makes a repeated capture return the stored reading instead of a new one.
- `devices` is rewritten from `EDGE_DEVICES` on every start (`REPLACE`).
