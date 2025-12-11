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

## Motivation
* Practical IoT Use Case: Air quality monitoring is critical for health and environmental applications.
* Embedded Linux Expertise: Demonstrates advanced skills in Yocto, device tree configuration, and system integration.
* Scalability & Maintainability: OTA updates allow remote maintenance without physical access.
* Security & Reliability: Using RAUC ensures signed, verified updates and rollback safety.
* Modern Architecture: Combines embedded hardware, real-time data streaming, and web technologies for a complete IoT solution.

## Target Build System
### Host OS:
* Ubuntu 22.04 LTS (or Debian-based Linux) – officially supported by Yocto Project.
### Yocto Release:
* Scarthgap (Yocto 4.x) – current stable release.

# Hardware Platform
* BeagleBone Black (BBB)
> Processor: TI AM335x ARM Cortex-A8
Interfaces: I²C, SPI, UART, Ethernet
Storage: microSD or eMMC
Documentation:

BeagleBone Black Official Page
BeagleBone Black System Reference Manual





Sensor:

Sensirion SCD41 Development Board

Measures CO₂, Temperature, Humidity
Interface: I²C
Documentation:

Sensirion SCD4x Datasheet

TBD: Mention the number and type of boards you would like to borrow from the department for your project or if you plan to source the hardware yourself.

# Open Source Projects Used
TBD: Mention any open source project content you intend to use with the project, beyond the base platform buildroot/yocto packages already used in assignments.

# Previously Discussed Content
TBD: Mention any content covered in previous assignments, lectures, or book sections you plan to use with the project as a basis. For instance, if you plan to use the aesdsocket or aesdchar componets either partially or completely.

# New Content
TBD: Mention the new content you plan to cover with your assignment, separating between items we've discussed in class already but not included in previous assignments and items we have not yet discussed in class.

# Shared Material
TBD: Detail any portion of the project leveraged from other coursework or using [components from previous semesters](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki) by yourself or others.

# Source Code Organization
TBD: Modify the content below:

Buildroot or Yocto Repository will be hosted at [TBD]

ApplicationX code will be hosted in in a repository at [TBD]

We request X additional repositories for application Y and Z.

# Group Overview
TBD: Fill in this section for group projects, delete it for individual projects

## Team project members:

TBD: list members.  List high level role in the project for each member

# Schedule Page
TBD: Include link to shared schedule wiki page below.