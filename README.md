# Smitch Smart Bulb Tasmota Flashing

> Reverse engineering and flashing a Smitch smart bulb using a CP2102 USB-to-TTL adapter and Tasmota firmware.

---

## Overview

This project documents the process of:

- Opening a Smitch smart bulb
- Identifying UART pins
- Entering ESP flash mode
- Flashing custom firmware
- Configuring Tasmota
- Enabling local smart-home control

The bulb uses an ESP-based module mounted on a **SY9-12.5W HPF** board.

---

## Why Flash Tasmota?

The stock firmware is cloud-dependent and limited.

Flashing Tasmota provides:

- Local control
- Better privacy
- Faster response
- MQTT support
- Home Assistant integration
- OTA firmware updates
- No dependency on vendor servers

---

## Hardware Used

| Component | Details |
|---|---|
| Smart Bulb | Smitch Smart Bulb |
| Main Board | SY9-12.5W HPF |
| USB Adapter | CP2102 USB-to-TTL |
| Firmware | Tasmota |

---

## Required Tools

- CP2102 USB-to-TTL adapter
- Jumper wires
- Soldering iron (recommended)
- Screwdriver / pry tools
- Windows PC
- Tasmotizer or esptool.py
- Tasmota firmware binary

---

## Safety Warning

⚠️ Smart bulbs operate directly from AC mains voltage.

Never connect:
- AC mains power
- USB TTL adapter

at the same time.

Only use **3.3V** during flashing.

Using 5V can permanently damage the ESP chip.

---

## UART Wiring

| CP2102 | ESP Module |
|---|---|
| TXD | RX |
| RXD | TX |
| GND | GND |
| 3.3V | 3.3V |

GPIO0 must be connected to GND during boot to enter flashing mode.

---

## Flashing Steps

### 1. Open the Bulb
Carefully remove the diffuser and expose the PCB.

### 2. Locate UART Pins
Identify:
- TX
- RX
- GND
- 3.3V
- GPIO0

### 3. Connect CP2102
Wire according to the UART table.

### 4. Enter Flash Mode
1. Hold GPIO0 to GND
2. Connect USB adapter
3. ESP enters bootloader mode
4. Release GPIO0

### 5. Flash Tasmota
Using Tasmotizer:

1. Select COM port
2. Select firmware binary
3. Erase flash
4. Flash firmware
5. Reboot device

---

## First Boot

After flashing:

1. Reboot bulb
2. Connect to Tasmota Wi-Fi AP
3. Open setup portal
4. Configure Wi-Fi
5. Access device using local IP

---

## Features After Flashing

- Local web control
- MQTT support
- Home Assistant integration
- OTA updates
- Cloud-free operation

---

## Common Problems

| Problem | Possible Cause |
|---|---|
| Failed to connect | GPIO0 not grounded |
| Device not detected | Driver issue |
| No serial communication | TX/RX reversed |
| Boot loop | Wrong firmware |
| Random disconnects | Weak jumper connection |

---

## Learning Outcomes

This project helped in understanding:

- UART communication
- ESP bootloader mode
- Firmware flashing
- Embedded systems basics
- IoT reverse engineering
- Smart device internals

---

## Reference

Base guide used during the project:

- https://github.com/raunak51299/Smitch-SmartBulb-Hacking

---

## Disclaimer

This project is for educational and research purposes only.

Perform hardware modifications at your own risk.

---

## License

MIT License

---

## Author

Vishakh R

