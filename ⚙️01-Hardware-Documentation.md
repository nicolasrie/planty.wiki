This page documents the hardware components, their purpose, and their connection to the ESP32-C3 used in Planty.

## Hardware Components

| Component | Description |
|---|---|
| ESP32-C3 SuperMini | Main microcontroller |
| 0.96-inch OLED Display | Displays live sensor readings |
| HW-038 Water Sensor | Measures soil moisture |
| LDR (Light Dependent Resistor) | Measures ambient brightness |

## ESP32-C3 SuperMini

The ESP32-C3 is the central component of Planty. It processes sensor readings, controls the OLED display, stores measurements locally, and provides a web server.

### Main Responsibilities

- Reading analog sensor values
- Processing and converting measurements
- Controlling the OLED display via I2C
- Connecting to Wi-Fi
- Hosting the web dashboard and REST API
- Storing historical data using LittleFS

## OLED Display

Planty uses a 0.96-inch SSD1306 OLED display with a resolution of 128 × 64 pixels.

Communication uses the I2C protocol.

### Pin Connections

| OLED Pin | ESP32-C3 GPIO |
|---|---|
| SDA | GPIO 5 |
| SCL | GPIO 6 |
| VCC | 3.3V (subject to module specifications) |
| GND | GND |

### Display Contents

The display shows:

- Plant Health header
- Soil moisture percentage
- Light level percentage

The display is initialized using the Adafruit SSD1306 and Adafruit GFX libraries.

## Soil Moisture Sensor

The HW-038 water sensor measures the electrical conductivity between its exposed sensor traces.

The ESP32-C3 reads its analog output and converts the measurement into a percentage.

### Pin Connections

| Connection | ESP32-C3 |
|---|---|
| Analog Output | GPIO 0 |
| VCC | According to sensor specifications |
| GND | GND |

The sensor is sampled five times. The average is calculated to reduce measurement fluctuations.

## Light Sensor (LDR)

The LDR measures ambient light intensity.

Its analog output is connected to GPIO 2.

### Pin Connections

| Connection | ESP32-C3 |
|---|---|
| Analog Input | GPIO 2 |

The sensor value is also averaged over five measurements.

**Note:** An LDR requires an appropriate voltage-divider circuit to produce a measurable analog voltage.

## Analog Measurement Processing

The ESP32-C3 uses `analogRead()` to obtain values in the expected 0–4095 range.

The measurements are converted into percentages:

- Soil moisture: 0–4095 → 0–100%
- Light level: 400–4095 → 0–100%

These values are constrained to the range of 0–100%.

The percentages are relative sensor readings, not calibrated physical measurements.

## Important Hardware Notes

- Check the voltage requirements of every sensor before connecting it.
- Ensure that analog signals never exceed the ESP32-C3's permitted input voltage.
- Sensor percentages should be calibrated using actual measurements.
- GPIO availability can depend on the exact ESP32-C3 board variant.