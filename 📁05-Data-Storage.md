This page explains how Planty stores sensor measurements locally and manages historical data.

## Overview

Planty uses the ESP32-C3's LittleFS filesystem to store measurement data.

No external database or cloud storage is required.

Historical measurements are saved in a CSV file named:

`/measurements.csv`

## LittleFS

LittleFS is a lightweight filesystem designed for embedded devices.

Planty uses it for:
- Storing measurement history
- Hosting the internal web dashboard
- Storing CSS files and other web resources

The filesystem is mounted during startup using:

```cpp
LittleFS.begin(true);
```

**Note:** The `true` parameter allows automatic formatting if mounting fails. This can erase existing LittleFS data.

## Measurement Format

Measurements are stored in CSV format.

The file uses the following structure:

```csv
timestamp,water,light
1794411000,65,78
1794411120,64,79
1794411240,62,81
```

| Column | Description |
|---|---|
| `timestamp` | Unix timestamp |
| `water` | Soil moisture percentage |
| `light` | Light level percentage |

Each measurement is stored as a separate line.

## Storage Interval

A new measurement is saved every 120 seconds (2 minutes).

Sensor readings are updated every 2 seconds, but only every 60th reading is stored.

## Historical Data

The REST API uses the CSV file to provide historical measurements.

The `/api/history` endpoint filters the stored data and returns only measurements from the last seven days.

Older measurements may still exist in the CSV file but are not included in the API response.

## File Size Management

Planty defines a maximum CSV file size of 500 KB.

```cpp
int maxFileSize = 500 * 1024;
```

When the file reaches this limit, the software attempts to rotate the file:

1. Create a temporary file.
2. Skip older measurements.
3. Copy the remaining measurements.
4. Replace the original CSV file.
5. Append the newest measurement.

The temporary file is named `/temp.csv`.

## Data Persistence

Measurements remain stored in LittleFS when Planty restarts, provided the filesystem is not erased or reformatted.