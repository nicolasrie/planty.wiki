This page documents the REST API provided by Planty.

The API allows external applications to retrieve current sensor measurements and historical measurement data.

## General Information

| Property | Value |
|---|---|
| Protocol | HTTP |
| Port | 80 |
| Data Format | JSON |
| Authentication | None implemented |
| Base URL | `http://ESP32-IP` |

The API is available regardless of whether the internal or external dashboard mode is selected.

## GET /api/status

Returns the latest sensor readings and the current Unix timestamp.

### Example Request

```http
GET http://192.168.178.XX/api/status
```

### Example Response

```json
{
  "water": 65,
  "light": 78,
  "timestamp": 1794411000
}
```

### Response Parameters

| Parameter | Type | Description |
|---|---|---|
| `water` | Integer | Current soil moisture percentage |
| `light` | Integer | Current light level percentage |
| `timestamp` | Integer | Current Unix timestamp |

The sensor values represent percentages between 0 and 100.

## GET /api/history

Returns historical sensor measurements from the last seven days.

The data is loaded from the locally stored `measurements.csv` file.

### Example Request

```http
GET http://192.168.178.XX/api/history
```

### Example Response

```json
[
  {
    "timestamp": 1794411000,
    "water": 65,
    "light": 78
  },
  {
    "timestamp": 1794421000,
    "water": 62,
    "light": 81
  }
]
```

### Response Parameters

| Parameter | Type | Description |
|---|---|---|
| `timestamp` | Integer | Unix timestamp of the measurement |
| `water` | Integer | Soil moisture percentage |
| `light` | Integer | Light level percentage |

Only measurements within the last seven days are included.

The endpoint streams the JSON response to avoid building the entire response in memory.

## Error Responses

The history endpoint can return the following errors:

| HTTP Status | Error | Description |
|---|---|---|
| 404 | History file not found | The CSV file does not exist |
| 503 | Time not synchronized | The ESP32 has no synchronized local time |

## Timestamp Format

All timestamps use Unix time (seconds since January 1, 1970, UTC). The configured timezone is Central European Time.

## Security Notice

The current implementation does not include authentication or HTTPS. The API should therefore only be exposed to trusted networks.