# Build and flash

> Languages: [[Русский|Build-and-flash]] · **English** · [[Français|FR-Compilation-et-flash]] · [[Español|ES-Compilacion-y-flasheo]]

## PlatformIO environment

The project uses the Arduino framework through PlatformIO. The default environment is `esp32-s3-touch-lcd-4-rev3`, with the `esp32s3_120_16_8-qio_opi` board profile, 115200-baud monitoring, 921600-baud upload, and `huge_app.csv` partitions.

Pinned dependencies:

- Arduino GFX Library 1.6.7;
- SensorLib 0.2.6;
- LVGL 8.4.0;
- NimBLE-Arduino 2.3.6.

## Commands

```text
pio run
pio run --target upload
pio device monitor
```

Clean build artifacts with:

```text
pio run --target clean
```

Select a port explicitly when needed:

```text
pio run --target upload --upload-port COM5
pio device monitor --port COM5
```

## Bootloader recovery

If upload does not start, reconnect USB, try another data cable and port, or hold BOOT, tap RESET, and release BOOT. A lower `upload_speed` can help with an unstable connection.

## Expected startup sequence

Serial output should report the heap and PSRAM check, I²C and GT911, ST7701 RGB panel, LVGL, configuration validation, NimBLE host, and passive scanning. A missing touch controller does not stop display or BLE. Missing OPI PSRAM prevents display initialization, but BLE diagnostics still continue.

After dependency upgrades, test a cold boot, long-running BLE reception, screen stability, GT911 coordinates, heap/PSRAM usage, and a clean build.
