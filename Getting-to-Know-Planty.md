# Welcome to the Planty Wiki!

Welcome to the official documentation of **Planty**, a smart plant monitoring system powered by the ESP32-C3.

Planty helps you keep track of your plant's environmental conditions by monitoring soil moisture and light intensity. The collected data is displayed directly on an OLED screen and can also be accessed through a local web dashboard.

This Wiki provides detailed information about Planty's hardware, software, functionality and implementation.

## About Planty

The goal of Planty is to create a simple and accessible system that makes monitoring plant conditions easier.

By combining sensors, a microcontroller and a web-based interface, Planty provides an overview of important environmental factors affecting your plant.

## What can Planty do?

- **Soil Moisture Monitoring** – Keeps track of the soil moisture level.
- **Light Monitoring** – Measures the surrounding light intensity.
- **Live OLED Display** – Shows current measurements directly on the device.
- **Web Dashboard** – Provides access to sensor data through a browser.
- **REST API** – Allows external applications to retrieve measurement data.
- **Local Data Storage** – Saves historical measurements for later access.

## Explore the Documentation

Use the following sections to learn more about Planty:

### Hardware Documentation

Learn about the ESP32-C3, sensors, OLED display and wiring.

### Software Architecture

Understand how the software works, how measurements are processed and how the different components interact.

### Web Dashboard

Explore the local dashboard and its functionality.

### REST API

Learn how to access current and historical sensor data using HTTP requests.

### Data Storage

Find out how Planty stores and manages historical measurements using LittleFS.

### Installation & Configuration

Follow the instructions to set up your own Planty system.

## Technical Overview

| Property | Description |
|---|---|
| Microcontroller | ESP32-C3 SuperMini |
| Programming Language | C++ |
| Framework | Arduino |
| Display | 0.96-inch OLED (SSD1306) |
| Sensors | LDR and HW-038 |
| Communication | WiFi / HTTP |
| Filesystem | LittleFS |