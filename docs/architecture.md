# Architecture

The Edge Service is one of the containers of the **OsoSense** software system (C4 model, chapter 4 of the OsoTerra Project Report). It runs on a local gateway (Raspberry Pi or PC) next to the plot. It is the link between the field devices and the platform: it validates each reading, compensates it to 25 °C, keeps it in SQLite and synchronizes it when there is connectivity.

## Context

```mermaid
flowchart LR
    producer["Producer"]
    advisor["Technical advisor"]
    hardware["Soil Sensing Hardware<br/>EC, moisture and temperature probes"]
    subgraph ososense["OsoSense software system"]
        embedded["Embedded Application<br/>ESP32"]
        edge["Edge Service<br/>Flask, Peewee"]
        api["RESTful API<br/>Modular Monolith, Spring Boot"]
        web["Web Application<br/>Angular"]
        mobile["Mobile Application<br/>Android"]
    end
    hardware -- "GPIO, ADC, 1-Wire" --> embedded
    embedded -- "JSON over HTTP, X-API-Key" --> edge
    edge -- "Reading batches, JSON over HTTPS, X-Edge-Api-Key" --> api
    web -- "JSON over HTTPS" --> api
    mobile -- "JSON over HTTPS" --> api
    producer --> mobile
    producer --> web
    advisor --> web
```

The field flow is **hardware → Embedded Application → Edge Service → RESTful API**. The platform never calls the Edge Service. The answer to each batch says how many readings it accepted and how many it discarded.

## Containers

```mermaid
flowchart TB
    subgraph field["Field: plot and local gateway"]
        embedded["Embedded Application<br/>ESP32 firmware"]
        edge["Edge Service<br/>Python 3.12, Flask"]
        edgedb[("Edge Local Database<br/>SQLite")]
    end
    subgraph cloud["Cloud"]
        api["RESTful API<br/>Spring Boot"]
        platformdb[("Platform Database")]
    end
    embedded -- "POST /api/v1/soil-readings" --> edge
    edge -- "Peewee ORM" --> edgedb
    edge -- "POST /api/v1/soil-readings/batches" --> api
    api -- "JDBC" --> platformdb
```

The field containers run outside the cloud to survive connectivity cuts. The container diagram of the whole solution, from the report:

![OsoSense container diagram](images/container-diagram.png)

## Bounded contexts in this repository

Each context follows the layers of the Backend: `domain`, `application`, `infrastructure` and `interfaces`.

| Folder | Context | Responsibility |
|---|---|---|
| `iam/` | Identity and Access Management (edge side) | Devices served by this gateway: activation code, platform device id, device API key and calibration factor. Loaded from `EDGE_DEVICES`. |
| `monitoring/` | Soil Monitoring (edge side) | Capture, validation, compensation, local buffer and synchronization of the readings. |
| `health/` | Health | Gateway status, platform reachability and buffer counts. |
| `shared/` | Shared kernel | SQLite connection (`init_db`) used by every context. |

`app.py` wires everything (`create_app`) and starts the `SyncScheduler` thread. `config.py` reads the settings from environment variables.

## Components

```mermaid
flowchart TB
    device["Embedded Application"]
    platform["RESTful API<br/>Telemetry Ingestion"]
    db[("Edge Local Database<br/>SQLite")]

    subgraph interfaces["Interfaces"]
        monitoringApi["monitoring_api<br/>soil readings endpoints"]
        healthApi["health_api<br/>GET /api/v1/health"]
    end
    subgraph application["Application"]
        auth["AuthApplicationService"]
        capture["CaptureReadingCommandHandler"]
        sync["SynchronizeBufferedReadingsCommandHandler"]
    end
    subgraph domain["Domain"]
        validation["ReadingValidationService"]
        compensation["TemperatureCompensationService"]
        authService["AuthService"]
    end
    subgraph infrastructure["Infrastructure"]
        deviceRepo["DeviceRepository"]
        readingRepo["PeeweeSoilReadingRepository"]
        client["PlatformSyncClient"]
        connectivity["ConnectivityMonitor"]
        scheduler["SyncScheduler"]
    end

    device --> monitoringApi
    monitoringApi --> auth
    monitoringApi --> capture
    monitoringApi --> sync
    auth --> authService
    auth --> deviceRepo
    capture --> validation
    capture --> compensation
    capture --> readingRepo
    capture --> sync
    scheduler --> sync
    sync --> readingRepo
    sync --> connectivity
    sync --> client
    client --> platform
    healthApi --> connectivity
    healthApi --> readingRepo
    deviceRepo --> db
    readingRepo --> db
```

The component diagram of Soil Monitoring in the Edge Service container, from the report:

![Soil Monitoring components in the Edge Service](images/soil-monitoring-edge-components.png)

## Key decisions

- **Store first, send after.** Every valid reading is saved as `PENDING` before any network call. A connectivity cut never loses a reading. See [reading-lifecycle.md](reading-lifecycle.md).
- **Compensation at the edge.** The 25 °C compensation runs on the fresh reading, with the calibration factor of each device.
- **Same idempotency as the platform.** One reading per device and instant, enforced by a unique index in SQLite and in the platform.
- **Two keys.** Each device has its own `X-API-Key` toward the Edge Service. The gateway uses a shared `X-Edge-Api-Key` toward the platform.
