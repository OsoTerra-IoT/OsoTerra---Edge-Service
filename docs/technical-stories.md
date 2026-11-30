# Technical Stories

The Edge Service has no end users, so its requirements are written as **Technical Stories** (role *developer*), as in section 3.1 of the OsoTerra Project Report. They belong to epic **EP11**:

> **EP11 · Capture and synchronization control in the field.** As a developer I want to capture, validate and synchronize the readings in the Edge Service so that no data is lost when connectivity is intermittent.

| ID | Title | Where it runs | Edge Service role |
|---|---|---|---|
| [TS06](#ts06--ingest-telemetry-from-the-edge) | Ingest telemetry from the Edge | Backend (RESTful API) | Client: sends the batches |
| [TS07](#ts07--capture-soil-readings) | Capture soil readings | Embedded Application (ESP32) | Server: receives each reading |
| [TS08](#ts08--compensate-electrical-conductivity) | Compensate electrical conductivity | **Edge Service** | Implements it |
| [TS09](#ts09--validate-out-of-range-readings) | Validate out-of-range readings | **Edge Service** | Implements it |
| [TS10](#ts10--synchronize-readings-without-connection) | Synchronize readings without connection | **Edge Service** | Implements it |

Test names refer to the files in [`tests/`](../tests). Run them with `.venv/Scripts/python -m pytest -q`.

---

## TS06 · Ingest telemetry from the Edge

**As a developer I want** an ingestion endpoint for readings **so that** the measurements stored in the Edge Service can be synchronized.

```gherkin
Scenario: Ingestion of a batch of readings
  Given the Edge Service sends a batch of readings with valid device credentials
  When the service processes the batch
  Then the service responds with status code 202
  And it confirms the number of accepted readings

Scenario: Batch with duplicated readings
  Given the Edge Service resends a batch with readings already registered
  When the service processes the batch
  Then the service discards the duplicates without an error
  And it confirms only the new readings
```

**Where it runs.** The endpoint (`POST /api/v1/soil-readings/batches`) lives in the Backend, in the Soil Monitoring context (`TelemetryIngestionController`).

**Edge side.** `PlatformSyncClient` (`monitoring/infrastructure/platform_sync_client.py`) is the client of that endpoint:

- It sends one batch per device: `{"deviceId": <platformDeviceId>, "readings": [...]}` with the `X-Edge-Api-Key` header.
- Any `2xx` is taken as accepted. It reads `id`, `acceptedCount` and `discardedCount` from the body.
- `400` means the batch is rejected. `401`, `404` and `5xx` mean retry later. A network error means the platform is unreachable.
- The local table also keeps one reading per device and instant (unique index on `platform_device_id, captured_at`), the same idempotency rule as the platform.

**Tests:** `test_platform_sync_client.py`: `test_sends_the_contract_payload_with_the_edge_key`, `test_bad_request_means_rejected`, `test_auth_or_missing_device_means_retry_later`, `test_server_error_is_flagged`, `test_connection_error_means_unreachable`, `test_local_timezone_converts_the_utc_capture_time`.

---

## TS07 · Capture soil readings

**As a developer I want** to capture the three soil variables periodically **so that** the telemetry flow is fed.

```gherkin
Scenario: Measurement cycle
  Given the device is powered and configured
  When the measurement interval elapses
  Then the embedded application captures the electrical conductivity, the moisture and the temperature
  And it transmits them to the Edge Service with their timestamp

Scenario: Sensor not responding
  Given the device is powered and configured
  When a sensor does not respond during the measurement cycle
  Then the embedded application records the sensor error
  And it transmits the available variables marking the missing one
```

**Where it runs.** The measurement cycle runs in the Embedded Application (ESP32, repository `OsoTerra---Embedded-Application`).

**Edge side.** The Edge Service is the receiver of each reading:

- `POST /api/v1/soil-readings` (`monitoring/interfaces/services.py`, `capture_reading`) authenticates the device with `deviceId` and the `X-API-Key` header (`AuthApplicationService.authenticate`, constant-time comparison in `AuthService`).
- `conductivityDsM` and `moisturePercent` are required. `temperatureCelsius` is optional, so a missing temperature probe still produces a reading (see TS08). `capturedAt` is optional and defaults to the gateway clock.
- A repeated capture (same device and instant) returns the stored reading with `200` instead of creating a new one.

**Tests:** `test_soil_readings_api.py`: `test_unknown_device_or_wrong_key_is_unauthorized`, `test_malformed_payloads_are_bad_requests`, `test_repeated_capture_returns_the_stored_reading`. `test_domain.py`: `TestDeviceSpec`.

---

## TS08 · Compensate electrical conductivity

**As a developer I want** to compensate the electrical conductivity for temperature **so that** the value is comparable between readings.

```gherkin
Scenario: Compensation applied
  Given the Edge Service receives a raw reading with its temperature
  When it processes the reading
  Then the Edge Service calculates the electrical conductivity compensated to 25 °C
  And it stores the compensated value together with the raw value

Scenario: Missing temperature
  Given the Edge Service receives a reading without temperature
  When it processes the reading
  Then the Edge Service stores only the raw value
  And it marks the reading as uncompensated
```

**Implementation.**

- `TemperatureCompensationService` (`monitoring/domain/services.py`) applies the linear model `factor = 1 / (1 + α · (T − 25))` and then `EC25 = EC · factor · calibrationFactor`. `α` comes from `COMPENSATION_COEFFICIENT` (default `0.02` per °C). The calibration factor belongs to each device (`EDGE_DEVICES`).
- The result is the `CompensationResult` value object: raw value, compensated value (3 decimals) and applied factor (4 decimals). The reading stores all three (`raw_conductivity_dsm`, `compensated_conductivity_dsm`, `compensation_factor`).
- `CaptureReadingCommandHandler` (`monitoring/application/services.py`) sets the status `UNCOMPENSATED` when there is no temperature. That reading stays in SQLite and is never sent.

**Tests:** `test_domain.py`: `TestTemperatureCompensation` (reference temperature, warmer soil, colder soil, calibration factor). `test_soil_readings_api.py`: `test_valid_reading_is_compensated_and_sent_right_away`, `test_calibration_factor_of_the_device_is_applied`, `test_reading_without_temperature_is_kept_raw_and_not_sent`.

---

## TS09 · Validate out-of-range readings

**As a developer I want** to discard physically impossible readings **so that** they do not pollute the historical series.

```gherkin
Scenario: Reading within range
  Given the Edge Service receives a reading within the physical range of the sensor
  When it processes the reading
  Then the Edge Service accepts it for compensation and sending

Scenario: Reading out of range
  Given the Edge Service receives a reading outside the physical range of the sensor
  When it processes the reading
  Then the Edge Service discards it and logs the event
  And it does not transmit it to the platform
```

**Implementation.**

- `ReadingValidationService.find_violation` (`monitoring/domain/services.py`) checks each value against a `SensorRange` value object:

  | Variable | Valid range |
  |---|---|
  | Electrical conductivity | 0 to 20 dS/m |
  | Moisture | 0 to 100 % |
  | Temperature (when present) | −10 to 60 °C |
  | `capturedAt` | no more than 1 minute ahead of the gateway clock |

- The limits are inclusive. A violation sets the status `DISCARDED` with the reason in `status_reason`, logs a warning and answers `422`. The reading is kept locally but never sent.

**Tests:** `test_domain.py`: `TestReadingValidation` (impossible values, values on the limits, missing temperature, future capture). `test_soil_readings_api.py`: `test_out_of_range_reading_is_discarded_and_never_sent`.

---

## TS10 · Synchronize readings without connection

**As a developer I want** to store the readings locally when there is no connectivity **so that** no information is lost in the field.

```gherkin
Scenario: No connectivity
  Given the Edge Service cannot communicate with the platform
  When it receives a reading from the device
  Then the Edge Service stores it in the local database
  And it marks it as pending synchronization

Scenario: Connectivity restored
  Given there are readings pending synchronization
  When communication with the platform is restored
  Then the Edge Service transmits the readings in chronological order
  And it marks them as synchronized once confirmed
```

**Implementation.**

- Every valid reading is stored first as `PENDING` in SQLite (`PeeweeSoilReadingRepository`). Then `CaptureReadingCommandHandler` tries to send it right away.
- `SynchronizeBufferedReadingsCommandHandler` checks `ConnectivityMonitor.is_online()` (TCP connection to the platform host). Offline, nothing is sent and the readings stay `PENDING`.
- `SyncScheduler` runs a cycle every `SYNC_INTERVAL_SECONDS` (default 30). `POST /api/v1/soil-readings/synchronizations` forces one.
- Each cycle sends the oldest readings first (`ORDER BY captured_at, id`), in batches of `SYNC_BATCH_SIZE` per device. A lock prevents two cycles from sending the same readings.
- Accepted batches become `SYNCHRONIZED` with the platform batch id. A failing device does not block the others. An unreachable platform stops the cycle. After `MAX_SERVER_ERRORS` server errors a reading becomes `DISCARDED (gave up)`.

**Tests:** `test_soil_readings_api.py`: `test_offline_readings_are_buffered_and_sent_in_chronological_order`, `test_unreachable_platform_keeps_readings_pending`, `test_platform_rejection_discards_the_batch`, `test_device_not_linked_yet_stays_pending_without_counting_as_server_error`, `test_repeated_server_errors_give_up_after_the_limit`, `test_one_failing_device_does_not_block_the_others`.
