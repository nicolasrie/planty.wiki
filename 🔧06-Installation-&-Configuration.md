This page explains how to set up Planty, configure the hardware, and upload the firmware and web files.

## Requirements

### Hardware

- ESP32-C3 SuperMini
- 0.96-inch SSD1306 OLED display
- HW-038 soil moisture sensor
- LDR with voltage divider
- Jumper wires
- USB cable

### Software

- Arduino IDE 2.x
- ESP32 board package by Espressif
- Adafruit GFX Library
- Adafruit SSD1306 Library

The following libraries are included in the ESP32 Arduino Core:

- WiFi
- WebServer
- LittleFS
- Wire
- time.h

## 1. Install the ESP32 Board Package

Open the Arduino IDE.

1. Navigate to Boards Manager.
2. Search for `esp32`.
3. Install the ESP32 package by Espressif Systems.
4. Select your ESP32-C3 board.

For the ESP32-C3 SuperMini, select a compatible ESP32-C3 board definition, such as `ESP32C3 Dev Module`.

## 2. Install Required Libraries

Open the Library Manager and install:

- Adafruit GFX Library
- Adafruit SSD1306

These libraries are required to control the OLED display.

## 3. Configure Wi-Fi Credentials

Rename `example_secrets.h` into `secrets.h`.

Add your Wi-Fi credentials:

```cpp
#define WiFi_SSID "Your_WiFi_Name"
#define WiFi_Password "Your_WiFi_Password"
```

Replace the example values with your actual network credentials.

## 4. Configure Dashboard Mode

Add the following configuration to `secrets.h`:

```cpp
#define External_Dashboard false
```

Available options:

| Value | Description |
|---|---|
| `false` | Enable the internal web dashboard |
| `true` | Use an external dashboard through the REST API |

The REST API is available in both modes.

## 5. Configure Hardware

Connect the components according to the [hardware documentation](⚙️01-Hardware-Documentation#pin-connections).

## 6. Upload the Web Files

The internal dashboard requires the following files:

- `index.html`
- `style.css`

Upload these files to the ESP32-C3 using a LittleFS upload tool compatible with your Arduino IDE installation.

In Arduino IDE 2.x, the upload command may be available through the command palette.

Search for:

`Upload LittleFS to Pico/ESP32` or the corresponding ESP32 LittleFS upload command provided by your installed tool.

## 7. Upload the Firmware

1. Open the main Planty sketch.
2. Select your ESP32-C3 board.
3. Select the correct serial port.
4. Compile the project.
5. Upload the firmware.

After uploading, open the Serial Monitor at 9600 baud.

## 8. First Startup

During startup, Planty performs the following operations:

1. Initializes the serial connection.
2. Starts the OLED display.
3. Displays the startup graphic.
4. Mounts LittleFS.
5. Connects to Wi-Fi.
6. Configures NTP time synchronization.
7. Starts the web server.

If the Wi-Fi connection succeeds, the local IP address is printed in the Serial Monitor.

## 9. Access the Dashboard

Make sure your computer or smartphone is connected to the same local network as Planty.

Open a browser and enter the IP address displayed in the Serial Monitor.

Example:

`http://192.168.178.XX`

If external dashboard mode is enabled, use the API endpoints instead.

## 10. Troubleshooting

| Problem | Possible Solution |
|---|---|
| Wi-Fi connection fails | Check credentials in `secrets.h` |
| Dashboard returns 404 | Check that `index.html` was uploaded to LittleFS |
| Sensor readings seem incorrect | Check wiring and calibrate sensor ranges |