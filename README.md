
# IoT-Based Cacao Fermentation Monitoring System

![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino_Cloud-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![PlatformIO](https://img.shields.io/badge/PlatformIO-F5822A?style=for-the-badge&logo=platformio&logoColor=white)
![IoT](https://img.shields.io/badge/Internet_of_Things-2563EB?style=for-the-badge)

A real-time IoT monitoring system designed to improve cacao fermentation through embedded systems, environmental sensing, cloud connectivity, and automated alerts.

Developed for a cacao agricultural cooperative in Tocache, San Martín, Peru.

## Project Overview

Cacao fermentation is a critical post-harvest process that determines the flavor, aroma, color, and overall quality of cacao beans.

In agricultural regions such as Tocache, fermentation is predominantly performed using traditional methods. Producers rely on personal experience, including smell, color, texture, and estimated fermentation time, resulting in significant variability between production batches.

This project addresses these challenges through an affordable IoT solution that enables continuous monitoring, early detection of unfavorable conditions, and data-driven decision-making.

## Hardware Prototype

<p align="center">
  <img src="images/Sistema.jpeg" alt="IoT hardware prototype" width="75%">
</p>

## Problem Statement

During a field visit to Tocache, several challenges were identified:

- Lack of continuous temperature and humidity monitoring.
- Absence of automated alerts for unfavorable fermentation conditions.
- Inconsistent monitoring practices among producers.
- Limited historical records and process traceability.
- Variability in cacao bean quality between production batches.
- Economic losses associated with inadequate fermentation.

These challenges highlight the need for an accessible, reliable, and scalable monitoring solution for local agricultural producers.

## Project Objectives

### General Objective

Design and implement an IoT-based monitoring system capable of recording temperature and humidity in real time and generating early alerts when environmental conditions deviate from configured fermentation thresholds.

The project aims to support the standardization of at least 80% of pilot fermentation processes and improve cacao bean quality.

### Specific Objectives

- Design an embedded IoT architecture using the ESP32 microcontroller.
- Integrate affordable temperature and humidity sensors.
- Implement real-time data transmission to Arduino IoT Cloud.
- Develop an automated alert system.
- Provide remote monitoring and historical data visualization.
- Validate the prototype with producers and quality control personnel.
- Refine the system based on real-world user feedback.

## Key Features

- Real-time environmental monitoring.
- Internal cacao mass temperature measurement.
- Ambient temperature and relative humidity measurement.
- Automated audible alerts.
- Cloud-based monitoring dashboard.
- Mobile and web accessibility.
- Historical data visualization.
- CSV data export.
- Configurable fermentation thresholds.
- Wi-Fi configuration through a captive portal.
- Modular embedded software architecture.
- Low-cost hardware implementation.

## Technology Stack

| Technology | Application |
|---|---|
| C++ | Embedded software development |
| ESP32 | Microcontroller and wireless connectivity |
| PlatformIO | Firmware development and compilation |
| Arduino IoT Cloud | Cloud connectivity and monitoring |
| SHT31 | Ambient temperature and humidity sensing |
| DS18B20 | Internal cacao mass temperature sensing |
| HTML | Wi-Fi configuration portal |
| I2C | SHT31 sensor communication |
| OneWire | DS18B20 sensor communication |
| Wi-Fi | Wireless data transmission |

## System Architecture

The system integrates physical sensors, embedded software, wireless communication, cloud services, and user-facing monitoring interfaces.

```mermaid
flowchart TD
    A[SHT31 Sensor] --> C[ESP32 Microcontroller]
    B[DS18B20 Sensor] --> C

    C --> D[Data Processing]
    D --> E[Threshold Evaluation]
    E --> F[Buzzer Alert]

    D --> G[Wi-Fi Connection]
    G --> H[Arduino IoT Cloud]

    H --> I[Web Dashboard]
    H --> J[Mobile Monitoring]
    H --> K[Historical Data]
    K --> L[CSV Export]

    M[Wi-Fi Configuration Portal] --> C
```

## Hardware Components

| Component | Specifications |
|---|---|
| ESP32 | Microcontroller with integrated Wi-Fi connectivity |
| SHT31 | Ambient temperature and relative humidity sensor |
| DS18B20 | Internal temperature sensor for the cacao mass |
| Buzzer | Audible alerts when configured thresholds are exceeded |

### SHT31 Sensor

- Temperature range: -40°C to +125°C.
- Relative humidity range: 0% to 100%.
- Temperature accuracy: approximately ±0.3°C.
- Relative humidity accuracy: approximately ±2%.
- Communication protocol: I2C.

### DS18B20 Sensor

- Temperature range: -55°C to +125°C.
- Temperature accuracy: approximately ±0.5°C within its specified accuracy range.
- Communication protocol: OneWire.
- Probe designed for internal temperature monitoring of the cacao mass.

## Hardware Configuration

| Component | ESP32 Pin | Description |
|---|---|---|
| SHT31 SDA | GPIO 26 | I2C Data |
| SHT31 SCL | GPIO 27 | I2C Clock |
| DS18B20 | GPIO 4 | OneWire communication |
| Buzzer | GPIO 25 | Digital output, active LOW |

## Connectivity and Communication

The system uses Wi-Fi connectivity to transmit sensor measurements to Arduino IoT Cloud.

A built-in captive portal simplifies network configuration, allowing users to configure local Wi-Fi credentials without modifying the firmware.

### Communication Features

- Local Wi-Fi network integration.
- Captive portal for initial configuration.
- Real-time cloud data synchronization.
- Remote access through internet-connected devices.
- Data transmission based on significant measurement changes.

## Real-Time Monitoring

The system monitors three primary variables:

| Parameter | Unit |
|---|---|
| Ambient temperature | °C |
| Ambient relative humidity | % |
| Internal cacao mass temperature | °C |

### Sampling Configuration

- Sensor reading interval: 30 seconds.
- Intelligent data transmission based on significant changes.
- Continuous threshold evaluation during fermentation.

## Automated Alert System

The embedded software evaluates sensor measurements against configurable fermentation thresholds.

### Configured Thresholds

| Parameter | Configured Value |
|---|---|
| Maximum ideal ambient temperature | 45°C |
| Critical temperature threshold | 52°C |
| Minimum relative humidity | 60% |
| Maximum relative humidity | 85% |

These values represent the project's configured monitoring thresholds and can be adjusted according to fermentation conditions and producer requirements.

### Alert Mechanisms

- Audible notifications through the buzzer.
- Visual alert indicators on the cloud dashboard.
- Early identification of unfavorable fermentation conditions.

## Cloud Monitoring Dashboard

<p align="center">
  <img src="images/dashboard.png" alt="Arduino IoT Cloud monitoring dashboard" width="100%">
</p>

The Arduino IoT Cloud dashboard provides a centralized interface for monitoring fermentation conditions.

### Dashboard Features

- Real-time temperature visualization.
- Relative humidity monitoring.
- Historical trend charts.
- Current fermentation status indicators.
- Visual alerts for threshold deviations.
- Remote monitoring from web and mobile devices.
- CSV data export for further analysis.

## Embedded Software Architecture

The firmware follows a modular architecture that separates sensor management, connectivity, monitoring, configuration, and user interfaces.

```text
prueba_sht31/
├── src/
│   ├── main.cpp
│   ├── thingProperties.h
│   ├── config/
│   │   └── config.h
│   ├── sensors/
│   │   └── sensors.h
│   ├── wifi/
│   │   └── wifi_manager.h
│   ├── monitoring/
│   │   └── monitoring.h
│   └── html/
│       └── pages.h
├── images/
│   ├── Sistema.jpeg
│   └── dashboard.png
├── platformio.ini
├── README.md
└── INSTRUCCIONES_COOPERATIVA.md
```

### Module Responsibilities

| Module | Responsibility |
|---|---|
| `main.cpp` | System initialization and execution loop |
| `thingProperties.h` | Arduino IoT Cloud configuration |
| `config/` | System constants and fermentation thresholds |
| `sensors/` | Sensor initialization and measurement acquisition |
| `wifi/` | Wireless connectivity and captive portal management |
| `monitoring/` | Monitoring logic and automated alerts |
| `html/` | Wi-Fi configuration web interface |

## Installation and Setup

### Prerequisites

- PlatformIO Core or PlatformIO IDE.
- Arduino IoT Cloud account.
- ESP32 development board.
- SHT31 sensor.
- DS18B20 temperature probe.
- Buzzer.
- Internet-connected Wi-Fi network.

### Build the Project

Open a terminal in the PlatformIO project directory.

```bash
pio lib install
pio run
```

### Upload the Firmware

Connect the ESP32 to your computer and execute:

```bash
pio run --target upload
```

### Serial Monitoring

```bash
pio device monitor
```

## Initial Configuration

1. Connect the hardware components according to the pin configuration.
2. Configure the Arduino IoT Cloud device and required cloud properties.
3. Upload the firmware to the ESP32.
4. Power on the device.
5. Connect to the `Fermentacion_Setup` Wi-Fi access point using the configured password.
6. Open the configuration portal at `http://192.168.4.1`.
7. Enter the local Wi-Fi network credentials.
8. Verify connectivity and sensor measurements.

Cloud credentials, device secrets, and network passwords must be configured locally and should never be committed to a public repository.

## Configurable Parameters

Fermentation monitoring thresholds can be modified in:

`src/config/config.h`

```cpp
const float TEMP_IDEAL_MAX = 45.0;
const float TEMP_CRITICA_MAX = 52.0;
const float HUMEDAD_MIN = 60.0;
const float HUMEDAD_MAX = 85.0;

const unsigned long INTERVALO_LECTURA = 30000;
```

These parameters allow the monitoring system to adapt to different environmental conditions and fermentation requirements.

## Operational Workflow

### 1. System Preparation

- Position the DS18B20 probe inside the cacao mass.
- Place the SHT31 sensor near the fermentation box.
- Power on the ESP32.
- Wait for the successful connection notification.

### 2. Fermentation Monitoring

- Collect temperature and humidity measurements automatically.
- Transmit measurements to Arduino IoT Cloud.
- Evaluate measurements against configured thresholds.
- Activate audible and visual alerts when deviations occur.
- Monitor fermentation conditions remotely.

### 3. Data Analysis

- Access the Arduino IoT Cloud dashboard.
- Review historical temperature and humidity trends.
- Export measurements in CSV format.
- Compare environmental conditions across fermentation batches.
- Use historical information to support process improvement.

## Software Dependencies

- WiFi
- WebServer
- Preferences
- Wire
- Adafruit SHT31
- OneWire
- DallasTemperature
- ArduinoIoTCloud

Dependencies are managed through PlatformIO.

## Technical Advantages

### Low-Cost Implementation

Uses affordable and widely available electronic components, making the system accessible to small agricultural producers.

### Modular Architecture

Separates hardware integration, connectivity, monitoring, and configuration to improve maintainability.

### Non-Invasive Installation

Designed to integrate with existing wooden fermentation boxes without requiring major structural modifications.

### Remote Accessibility

Enables producers and quality control personnel to monitor fermentation conditions from internet-connected devices.

### Automated Monitoring

Reduces dependence on continuous manual measurements and supports early detection of unfavorable conditions.

## Expected Impact

The system was designed to support the following project targets:

- Standardization of at least 80% of pilot fermentation processes.
- A targeted 30% reduction in rejected production batches.
- Improved cacao bean quality and potential market value.
- Improved process traceability through historical records.
- Reduced dependence on manual environmental measurements.
- Greater accessibility to fermentation monitoring data.

These figures represent project objectives rather than experimentally verified outcomes.

## Limitations and Future Improvements

Potential extensions include:

- Long-term field validation across multiple fermentation batches.
- Battery optimization for extended autonomous operation.
- Improved environmental protection for electronic components.
- Offline data storage during network interruptions.
- Multi-device monitoring for multiple fermentation boxes.
- Advanced statistical analysis of fermentation measurements.
- Machine learning models for fermentation quality prediction.
- Batch identification and QR-based traceability.

These features represent potential future developments and are not presented as implemented functionality.

## Application Areas

- Precision Agriculture
- Industrial IoT
- Environmental Monitoring
- Embedded Systems
- Smart Farming
- Agricultural Quality Control
- Remote Sensor Monitoring
- Data-Driven Process Optimization

## Developer and Collaborators

**Marco Sabino**

IoT System Designer and Embedded Software Developer.

Developed as an academic project in collaboration with an agricultural cacao cooperative in Tocache, San Martín, Peru.

## Academic and Social Context

This project combines computer science, embedded software engineering, electronics, sensor integration, and cloud computing to address a real agricultural challenge.

Its primary purpose is to demonstrate how accessible technology can support local producers and improve agricultural process monitoring.

## License

This project was developed for academic purposes and to support cacao quality improvement initiatives in the San Martín region of Peru.

No explicit open-source license is currently specified.

