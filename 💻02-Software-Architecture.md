This page explains the software structure of Planty and how its individual components interact.

## Overview

Planty runs on an ESP32-C3 using the Arduino framework.

The software combines sensor monitoring, local display output, Wi-Fi connectivity, a web server, and local data storage.

## Main Components

The software consists of the following components:

| Component | Responsibility |
|---|---|
| Sensor Management | Reads and processes sensor values |
| OLED Interface | Displays current measurements |
| Wi-Fi Manager | Establishes and maintains Wi-Fi connectivity |
| Web Server | Handles incoming HTTP requests |
| REST API | Provides sensor data in JSON format |
| Data Storage | Saves historical measurements |
| Time Management | Synchronizes time using NTP |

## Program Initialization

During `setup()`, the following operations are performed:

1. Initialize serial communication.
2. Initialize the I2C interface.
3. Initialize the OLED display.
4. Display the Planty startup graphic.
5. Mount the LittleFS filesystem.
6. Connect to the configured Wi-Fi network.
7. Configure the timezone and NTP time synchronization.
8. Register the HTTP routes.
9. Start the web server.

If the initial Wi-Fi connection fails, Planty continues operating and attempts to reconnect later.

## Main Loop

The `loop()` function continuously handles incoming HTTP requests and performs periodic tasks.

The main operations are:

- Process incoming web server requests.
- Read sensor values every 2 seconds.
- Update the OLED display.
- Save measurements every 2 minutes.
- Check the Wi-Fi connection and attempt reconnection if necessary.

## Sensor Processing

Both sensors are read five times per measurement cycle.

The arithmetic average is calculated to reduce fluctuations.

The resulting values are mapped to percentages and constrained to the range of 0–100%.

## Timing

| Operation | Interval |
|---|---|
| Sensor readings | 2 seconds |
| OLED updates | 2 seconds |
| Historical data storage | 120 seconds |
| Wi-Fi reconnection attempts | 10 seconds |

## Communication Architecture

Planty supports two dashboard modes.

**Internal Dashboard**

The ESP32-C3 hosts the web dashboard itself. The HTML and CSS files are stored in LittleFS and served directly to the browser.

**External Dashboard**

The ESP32-C3 provides its REST API while the dashboard is hosted externally.

The API remains available in both modes.

## Libraries

The project uses the following libraries:

- `Wire.h` – I2C communication
- `Adafruit_GFX.h` – Graphics functions
- `Adafruit_SSD1306.h` – OLED display control
- `WiFi.h` – Wi-Fi connectivity
- `WebServer.h` – HTTP server
- `LittleFS.h` – Local filesystem
- `time.h` – Time synchronization and timestamps