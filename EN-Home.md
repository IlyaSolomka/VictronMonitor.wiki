# Victron Monitor

> Languages: [[Русский|Home]] · **English** · [[Français|FR-Accueil]] · [[Español|ES-Inicio]]

Victron Monitor is an offline dashboard for **Victron Energy** devices, built for the **Waveshare ESP32-S3-Touch-LCD-4, SKU 28154, hardware revision 3**. The firmware receives BLE Instant Readout advertisements, decrypts them locally, and displays the most important electrical values on the 480 × 480 touch screen.

No Wi-Fi, cloud service, or BLE connection to a Victron device is required: the ESP32-S3 only listens passively for advertisements.

> This firmware targets the 4-inch Rev3 board. It is not intended for ESP32-S3-Touch-LCD-4.3, ESP32-S3-Touch-LCD-4B, or another hardware revision without adapting the pinout and drivers.

## Features

- up to 16 configured Victron devices;
- filtering by Bluetooth MAC address;
- Instant Readout decryption with a per-device 128-bit bind key;
- published layouts for MPPT, SmartShunt/BMV, inverters, chargers, DC-DC, Smart Lithium, Lynx Smart BMS, VE.Bus, Multi RS, Orion XS, and other record types;
- four context-sensitive metrics for the selected device;
- `WAITING`, `LIVE`, `STALE`, and `ALARM` states, plus Victron operating states;
- RSSI, Product ID, and record type metadata;
- touch navigation between devices;
- serial diagnostics at 115200 baud.

## Start here

1. Confirm the board in [[Hardware platform|EN-Hardware]].
2. Obtain the MAC address and bind key from VictronConnect.
3. Create `include/config.h` using [[Device configuration|EN-Configuration]].
4. Follow [[Build and flash|EN-Build-and-flash]].
5. If the device remains in `WAITING`, see [[Troubleshooting|EN-Troubleshooting]].

## Documentation

- [[Quick start|EN-Quick-start]]
- [[Device configuration|EN-Configuration]]
- [[Build and flash|EN-Build-and-flash]]
- [[Hardware platform|EN-Hardware]]
- [[Supported devices and data|EN-Supported-devices-and-data]]
- [[Architecture|EN-Architecture]]
- [[User interface and states|EN-User-interface]]
- [[Troubleshooting|EN-Troubleshooting]]
- [[Security and limitations|EN-Security-and-limitations]]

## Links and license

- [Source code](https://github.com/IlyaSolomka/VictronMonitor)
- [README](https://github.com/IlyaSolomka/VictronMonitor/blob/main/README.md)
- [Waveshare product page](https://www.waveshare.com/esp32-s3-touch-lcd-4.htm)
- [Waveshare documentation](https://www.waveshare.com/wiki/ESP32-S3-Touch-LCD-4)
- [VictronConnect](https://www.victronenergy.com/support-and-downloads/software#victronconnect-app)

The project is licensed under **GNU GPL-3.0-or-later**. See [LICENSE](https://github.com/IlyaSolomka/VictronMonitor/blob/main/LICENSE) and [NOTICE](https://github.com/IlyaSolomka/VictronMonitor/blob/main/NOTICE).
