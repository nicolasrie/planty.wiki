This page describes the web dashboard of Planty, which provides access to current plant sensor readings through a browser.

## Overview

Planty provides two different dashboard modes:

- **Internal Dashboard:** The ESP32-C3 hosts the dashboard locally.
- **External Dashboard:** An external application uses the ESP32-C3 REST API to display the sensor data.

Both modes use the same sensor data and REST API.

## Internal Dashboard

![Dashboard Preview](https://github.com/nicolasrie/planty/blob/cdd3bbf9f88051866290e95f0b7fd48e816e4cf8/assets/dashboard.png?raw=true)

In internal mode, the ESP32-C3 serves the dashboard directly from its LittleFS filesystem.

The dashboard is accessible through the device's local IP address.

For example:

`http://192.168.178.XX`

The following files are required:

| File | Purpose |
|---|---|
| `index.html` | Dashboard structure and content |
| `style.css` | Dashboard styling |

The ESP32 loads these files from LittleFS and sends them to the browser.

## Dynamic Sensor Values

The HTML file contains placeholders that are replaced with the latest sensor readings before the page is delivered.

| Placeholder | Description |
|---|---|
| `%WATER_VAL%` | Current soil moisture percentage |
| `%LIGHT_VAL%` | Current light level percentage |

The replacement is performed using Arduino's `String.replace()` function.

## External Dashboard

When `External_Dashboard` is set to `true`, the internal dashboard routes are not registered.

Instead, an external dashboard can retrieve the current measurements through the REST API.

Available endpoints:

- `/api/status`
- `/api/history`

This allows Planty to be integrated into independently hosted dashboards and other applications.

[Read more about the REST API.](🤝04-REST-API)

## Dashboard Configuration

The dashboard mode is configured in `secrets.h`:

```cpp
#define External_Dashboard false
```

- `false`: Internal dashboard enabled.
- `true`: External dashboard mode enabled.

The REST API remains available in both configurations.

## Requirements

For the internal dashboard:

- A functioning Wi-Fi connection
- `index.html` uploaded to LittleFS
- `style.css` uploaded to LittleFS

For an external dashboard:

- Network access to the ESP32-C3
- Support for HTTP requests
- Support for JSON responses