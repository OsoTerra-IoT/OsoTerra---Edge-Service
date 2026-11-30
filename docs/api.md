# API

Base URL: `http://<gateway>:5000` (`EDGE_HOST`, `EDGE_PORT`). All bodies are JSON. The endpoints are defined in `monitoring/interfaces/services.py` and `health/interfaces/services.py`.

| Method | Path | Used by |
|---|---|---|
| POST | [`/api/v1/soil-readings`](#post-apiv1soil-readings) | Embedded Application |
| GET | [`/api/v1/soil-readings`](#get-apiv1soil-readings) | Maintenance and demos |
| POST | [`/api/v1/soil-readings/synchronizations`](#post-apiv1soil-readingssynchronizations) | Maintenance and demos |
| GET | [`/api/v1/health`](#get-apiv1health) | Monitoring of the gateway |

## Reading resource

Every reading endpoint answers with this shape:

```json
{
  "id": 12,
  "deviceId": "OS-014",
  "platformDeviceId": 1,
  "rawConductivityDsM": 2.1,
  "compensatedConductivityDsM": 2.0,
  "compensationFactor": 0.9524,
  "moisturePercentage": 38.0,
  "temperatureCelsius": 27.5,
  "capturedAt": "2026-11-30T15:04:05.000Z",
  "status": "SYNCHRONIZED",
  "statusReason": null,
  "platformBatchId": 41
}
```

- `deviceId` is the activation code printed on the device. `platformDeviceId` is the id the platform gave it.
- `capturedAt` is always in UTC.
- `status` is one of `PENDING`, `SYNCHRONIZED`, `DISCARDED` or `UNCOMPENSATED` (see [reading-lifecycle.md](reading-lifecycle.md)).

## POST /api/v1/soil-readings

Captures one reading from a device. Header `X-API-Key: <device key>` is required.

Request:

```json
{
  "deviceId": "OS-014",
  "conductivityDsM": 2.1,
  "moisturePercent": 38.0,
  "temperatureCelsius": 27.5,
  "capturedAt": "2026-11-30T15:04:05Z"
}
```

| Field | Required | Notes |
|---|---|---|
| `deviceId` | Yes | Activation code configured in `EDGE_DEVICES`. |
| `conductivityDsM` | Yes | Number, dS/m. |
| `moisturePercent` | Yes | Number, %. |
| `temperatureCelsius` | No | Number, °C. Without it the reading is `UNCOMPENSATED`. |
| `capturedAt` | No | ISO-8601. Without an offset it is taken as UTC. Without the field, the gateway clock is used. |

Responses:

| Code | When | Body |
|---|---|---|
| `201` | New reading stored (`PENDING`, `SYNCHRONIZED` or `UNCOMPENSATED`). | Reading resource |
| `200` | Same device and `capturedAt` as a stored reading. | The stored reading |
| `400` | Body is not a JSON object, a required field is missing, a field is not a number or `capturedAt` is not ISO-8601. | `{"message": "'conductivityDsM' is required"}` |
| `401` | Unknown `deviceId` or wrong `X-API-Key`. | `{"message": "Unknown device or invalid X-API-Key"}` |
| `422` | Physically impossible value or `capturedAt` more than 1 minute in the future. | Reading resource with `status: DISCARDED` and the reason |

Example of a `422` body:

```json
{
  "id": 13,
  "deviceId": "OS-014",
  "rawConductivityDsM": 25.0,
  "compensatedConductivityDsM": null,
  "status": "DISCARDED",
  "statusReason": "Conductivity 25.0 dS/m is outside [0.0, 20.0]"
}
```

(Fields not shown keep the shape of the reading resource.)

## GET /api/v1/soil-readings

Lists the latest readings, newest first.

| Query parameter | Default | Notes |
|---|---|---|
| `status` | all | `PENDING`, `SYNCHRONIZED`, `DISCARDED` or `UNCOMPENSATED` (case-insensitive). |
| `limit` | `50` | Maximum `500`. |

Example: `GET /api/v1/soil-readings?status=PENDING&limit=10`

| Code | When | Body |
|---|---|---|
| `200` | Always, except below. | Array of reading resources |
| `400` | Unknown `status`. | `{"message": "Unknown status 'LOST'"}` |

## POST /api/v1/soil-readings/synchronizations

Runs one synchronization cycle now (the scheduler also runs one every `SYNC_INTERVAL_SECONDS`). No body.

Response `200`:

```json
{
  "attempted": true,
  "platformReachable": true,
  "synchronized": 4,
  "rejected": 0,
  "givenUp": 0,
  "stillPending": 0
}
```

- `attempted` is `false` when nothing is pending or another cycle is already running.
- `platformReachable` is `null` when the cycle was not attempted.

## GET /api/v1/health

Response `200`:

```json
{
  "status": "UP",
  "platformReachable": true,
  "readings": {
    "PENDING": 0,
    "SYNCHRONIZED": 120,
    "DISCARDED": 2,
    "UNCOMPENSATED": 1
  }
}
```

## Outgoing call to the platform

The Edge Service is also a client of the RESTful API (`PlatformSyncClient`).

`POST {PLATFORM_BASE_URL}/api/v1/soil-readings/batches` with header `X-Edge-Api-Key: <EDGE_API_KEY>`:

```json
{
  "deviceId": 1,
  "readings": [
    {
      "rawConductivityDsM": 2.1,
      "compensatedConductivityDsM": 2.0,
      "compensationFactor": 0.9524,
      "moisturePercentage": 38.0,
      "temperatureCelsius": 27.5,
      "capturedAt": "2026-11-30T10:04:05.000"
    }
  ]
}
```

- `deviceId` here is the platform device id.
- `capturedAt` has no offset. It is in the gateway's local time, or in UTC when `PLATFORM_TIMEZONE=utc`.
- The client reads `id`, `acceptedCount` and `discardedCount` from a `2xx` answer. How each other answer is handled is in [reading-lifecycle.md](reading-lifecycle.md).
