# Home Monitoring System using IoT

## Overview

The main goal of this project is to build a smart home environmental monitoring system from scratch. This will allow me to learn the fundamentals of **IoT architectures, time-series databases, microcontrollers, and network protocols**.

> My long-term goal is to build a fully automated, energy-efficient edge computing system that optimizes data storage and provides real-time home analytics.

---

## Key Objectives

* **MQTT Protocol Implementation:** Mastering lightweight, real-time machine-to-machine communication between edge devices and a central gateway.

* **Data Aggregation & Optimization:** Implementing smart data filtering (e.g., calculating averages) to minimize network traffic and optimize database storage.

* **Containerized Infrastructure:** Deploying and managing the entire backend stack (Broker, DB, Visualization) using Docker on a Raspberry Pi.

---

## Tech Stack

| Category | Technology |
| :--- | :--- |
| **Edge Language** | C++ (Arduino/ESP32 framework) |
| **Backend Language**| Python |
| **Edge Platform** | ESP32 Mini |
| **Gateway Platform**| Raspberry Pi |
| **Database** | InfluxDB (Time-series) |
| **Visualization** | Grafana |
| **Deployment** | Docker & Docker Compose |

---

## Hardware Stack

| Category | Component / Model | Specification |
| :--- | :--- | :--- |
| **Microcontroller** | ESP32 Mini | Wi-Fi enabled MCU |
| **Environment Sensor**| *[e.g., DHT22 / BME280]* | Temperature & Humidity |
| **Light Sensor** | *[e.g., Photoresistor / BH1750]* | Ambient light measurement |
| **Gateway** | Raspberry Pi *[Model e.g., 4 / 5]* | Central hub running 24/7 |
| **Power Supply** | USB-C Cable | Steady power for prototyping |

---

## Documentation (Chapters)

Explore the detailed progress and technical specifications in the chapters below:

1. **[Hardware & Sensors](./.docs/hardware.md)** – ESP32 wiring, pinouts, and sensor calibration.
2. **[Network & MQTT](./.docs/network.md)** – Broker setup, topic topology, and payload structures.
3. **[Database & Backend](./.docs/backend.md)** – Docker configurations, InfluxDB buckets, and Python ingestion scripts.
4. **[Development Log](./.docs/devlog.md)** – A chronological journal of progress and solved challenges.

---

## Current Status (Work in Progress)

- [x] Project vision and scope definition
- [ ] Testing Wi-Fi communication on ESP32 Mini
- [ ] Building the physical prototype sensor box (USB-C powered)
- [ ] Setting up Mosquitto MQTT broker on Raspberry Pi via Docker
- [ ] Writing the Python data-ingestion script for InfluxDB
- [ ] Designing the Grafana dashboard for real-time visualization

---

## Contact & Author

* Created by Kacper Łuszcz
* Feel free to reach out if you have any questions or suggestions
