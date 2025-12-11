# Overview
This project implements an embedded Linux system on a BeagleBone Black using Yocto. It connects to a Sensirion SCD41 sensor via I²C to measure CO₂ concentration, temperature, and humidity. The collected data is published through MQTT and visualized in real time on a web dashboard accessible from any client device. The system supports secure OTA updates using RAUC and SSH, ensuring reliability and maintainability.

### Goals

Yocto-based Linux Image for BeagleBone Black with integrated services:
* Mosquitto MQTT broker (with WebSocket support)
* Nginx web server for dashboard
* Custom C++ agent for sensor data acquisition and MQTT publishing

### Sensor Integration:
* Read CO₂, temperature, and humidity from SCD41 via I²C
* Format data as JSON and publish to MQTT topics

### Data Visualization:
* Web dashboard (HTML + JavaScript) using MQTT over WebSockets
* Real-time charts for CO₂, temperature, and humidity

### Secure OTA Updates:
* Implement A/B partitioning with RAUC
* Deploy signed update bundles via SSH
* Ensure rollback capability on failure

### Motivation
* Practical IoT Use Case: Air quality monitoring is critical for health and environmental applications.
* Embedded Linux Expertise: Demonstrates advanced skills in Yocto, device tree configuration, and system integration.
* Scalability & Maintainability: OTA updates allow remote maintenance without physical access.
* Security & Reliability: Using RAUC ensures signed, verified updates and rollback safety.
* Modern Architecture: Combines embedded hardware, real-time data streaming, and web technologies for a complete IoT solution.

# Target Build System
### Host OS:
* Ubuntu 22.04 LTS (or Debian-based Linux) – officially supported by Yocto Project.
### Yocto Release:
* Scarthgap (Yocto 4.x) – current stable release.

# Hardware Platform
### BeagleBone Black (BBB)
* Processor: TI AM335x ARM Cortex-A8
* Interfaces: I²C, SPI, UART, Ethernet
* Storage: microSD or eMMC
* Documentation, BeagleBone Black Official Page, BeagleBone Black System Reference Manual

###  Sensor:
* Sensirion SCD41 Development Board
* Measures CO₂, Temperature, Humidity
* Interface: I²C
* Documentation: [Sensirion SCD4x Datasheet](https://sensirion.com/products/catalog/SCD41)

# Open Source Projects Used
[Sensirion I2C SCD4X embedded Library](https://github.com/Sensirion/embedded-i2c-scd4x.git)

# Previously Discussed Content
I plan to leverage concepts and code patterns from earlier assignments and lectures in the Linux Embedded Systems specialization:
### Yocto Build Concepts
From previous labs on creating custom layers and recipes, I will reuse the approach for building a custom application layer (meta-marko) and integrating additional packages (e.g., Mosquitto, Nginx).
### Device Communication
The I²C interaction with the SCD41 sensor will build on techniques learned in assignments involving Linux device interfaces and /dev/i2c-* usage.
### Socket Programming (aesdsocket)
While I won’t directly use aesdsocket, the knowledge of network communication and message handling from that assignment informs the MQTT client implementation and message flow.
### Character Device (aesdchar)
Concepts from the aesdchar assignment (buffering, data integrity) will influence how sensor data is structured and transmitted reliably over MQTT.
### Multithreading and Synchronization
Techniques from earlier labs will be applied in the C++ agent for handling periodic sensor reads and MQTT publishing without blocking.
### Build Automation and Cross-Compilation
The Yocto-based build process will reuse skills from prior exercises on cross-compiling and integrating custom applications into an embedded Linux image.

# New Content
## Topics Discussed in Class but Not Included in Previous Assignments
### Yocto BSP Customization
Using meta-ti for BeagleBone Black and adding custom layers for application integration.
### Device Tree Overlays
Configuring I²C pins for the SCD41 sensor and ensuring proper hardware mapping.
### WebSocket Integration with MQTT
Extending Mosquitto configuration to support WebSockets for browser-based clients.
### Secure OTA Updates with RAUC
Implementing A/B partitioning and signed bundle deployment via SSH.
## Topics Not Yet Discussed in Class
### Sensirion SCD41 Sensor Integration
Reading CO₂, temperature, and humidity via I²C using Linux APIs.
### C++ MQTT Client Development
Using Eclipse Paho C++ library for robust MQTT publishing from the embedded device.
### Web Dashboard Development
Building a real-time visualization using HTML, JavaScript, and Chart.js for IoT data.
### TLS for MQTT and WebSockets
Adding encryption for secure data transmission between device and client.
### RAUC Key Management
Generating and managing X.509 certificates for signed OTA bundles.

# Shared Material
TBD: Detail any portion of the project leveraged from other coursework or using [components from previous semesters](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki) by yourself or others.

# Source Code Organization

Yocto Repository will be hosted at (https://github.com/cu-ecen-aeld/final-project-MarkoHammersen)
scd4x application code will be hosted in in a repository at (https://github.com/Sensirion/embedded-i2c-scd4x.git)

# Team project members:
Marko - Developer

# Schedule Page

# Project Schedule Plan

## Overall Timeline
- **Duration:** ~3 weeks (3 sprints, each ~10 hours)
- **Framework:** Scrum (with backlog, sprint planning, daily check-ins, review/demo)

---

## Sprint 1: Yocto Base + Sensor Integration
**Goal:** Build Yocto image for BeagleBone Black, enable I²C, read SCD41 sensor, publish MQTT locally.

| **Task**                                              | **Est. Time** |
|-------------------------------------------------------|--------------|
| Set up Yocto build environment (Ubuntu host)         | 2h |
| Add layers: `meta-ti`, `meta-openembedded`, `meta-rauc`, custom layer | 1h |
| Configure `local.conf` and `bblayers.conf`           | 1h |
| Build minimal image with Mosquitto + SSH             | 2h |
| Implement C++ agent for SCD41 (I²C read + JSON)      | 3h |
| Test MQTT publish with `mosquitto_sub`               | 1h |

**Deliverable:**  
- Bootable Yocto image on BBB  
- Sensor data published to MQTT topic locally  

---

## Sprint 2: Web Dashboard + MQTT/WebSockets
**Goal:** Visualize sensor data in real time via browser.

| **Task**                                              | **Est. Time** |
|-------------------------------------------------------|--------------|
| Configure Mosquitto for WebSockets (port 9001)       | 1h |
| Add Nginx to Yocto image                              | 1h |
| Develop HTML/JS dashboard (Paho MQTT client + Chart.js) | 4h |
| Integrate dashboard into Yocto image (`nginx bbappend`) | 2h |
| End-to-end test: sensor → MQTT → browser             | 2h |

**Deliverable:**  
- Web dashboard accessible via BBB IP  
- Live CO₂/Temp/RH charts  

---

## Sprint 3: Secure OTA Updates
**Goal:** Implement RAUC-based A/B OTA updates via SSH.

| **Task**                                              | **Est. Time** |
|-------------------------------------------------------|--------------|
| Integrate RAUC into Yocto image                      | 2h |
| Configure A/B slots and `system.conf`                | 2h |
| Generate signed RAUC bundle                          | 2h |
| Deploy update via SSH (`scp + rauc install`)         | 2h |
| Test rollback scenario                                | 2h |

**Deliverable:**  
- OTA update mechanism working  
- Signed bundle deployed remotely  
- Rollback verified  

---

## Scrum Ceremonies
- **Sprint Planning:** 30 min before each sprint  
- **Daily Check-in:** 10 min (async if solo)  
- **Sprint Review/Demo:** 30 min after each sprint  
- **Retrospective:** 15 min  

---

### Definition of Done
- Working Yocto image with integrated services  
- Sensor data visible on dashboard  
- OTA update tested and rollback verified  
