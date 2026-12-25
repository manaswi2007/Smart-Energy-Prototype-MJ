# Arduino IDE Source Code – Smart Energy Monitoring Prototype

## Overview
This folder contains the Arduino IDE source code for the Smart Energy Monitoring Prototype. The system uses an ESP32 microcontroller to monitor the electrical parameters of household appliances and calculate their energy consumption and electricity cost.

## Hardware Components
- ESP32 Development Board
- ACS712 5A Current Sensor
- ZMPT101B Voltage Sensor
- 16×2 LCD Display with I2C
- Green LED
- Red LED
- Breadboard and Jumper Wires

## Software and Tools
- Arduino IDE
- ESP32 Board Package
- Blynk IoT Platform
- Required Arduino Libraries

## Features
- Real-time voltage measurement.
- Current measurement using ACS712.
- Power calculation.
- Energy consumption monitoring (kWh).
- Electricity cost estimation (₹).
- Live readings on a 16×2 LCD.
- Remote monitoring through the Blynk dashboard.

## Working Principle
The ZMPT101B voltage sensor measures the appliance voltage, while the ACS712 sensor measures the current consumed by the connected appliance.

The ESP32 processes the sensor readings and calculates power, energy consumption, and estimated electricity cost. The measured parameters are displayed on the LCD and transmitted to the Blynk IoT dashboard for remote monitoring.

## How to Run the Code

1. Install Arduino IDE on your computer.
2. Install the ESP32 board package.
3. Install the required Arduino libraries.
4. Open the `.ino` source code in Arduino IDE.
5. Configure your Wi-Fi credentials.
6. Configure the Blynk authentication details.
7. Select the appropriate ESP32 board and COM port.
8. Connect the sensors and LCD according to the circuit connections.
9. Verify and upload the program to the ESP32.
10. Open the Blynk dashboard to monitor the readings.

## Monitored Parameters

| Parameter | Unit |
|---|---|
| Voltage | V |
| Current | A |
| Power | W |
| Energy Consumption | kWh |
| Electricity Cost | ₹ |

## Applications
- Household appliance energy monitoring.
- Electrical power consumption analysis.
- Energy usage awareness.
- Smart energy management systems.

## Project Information

**Project Title:** Smart Energy Monitoring Prototype

**Microcontroller:** ESP32

**Programming Environment:** Arduino IDE

**IoT Platform:** Blynk

**Application Area:** Embedded Systems and Smart Energy Monitoring

---

Developed as an academic project to demonstrate ESP32 programming, sensor interfacing, electrical parameter measurement, and IoT-based energy monitoring.
