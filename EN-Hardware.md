# Hardware platform

> Languages: [[Русский|Hardware]] · **English** · [[Français|FR-Materiel]] · [[Español|ES-Hardware]]

## Supported board

The target is **Waveshare ESP32-S3-Touch-LCD-4, SKU 28154, hardware Rev3**:

- ESP32-S3;
- 16 MB flash and 8 MB OPI PSRAM;
- 4-inch 480 × 480 RGB display;
- ST7701 panel controller;
- GT911 capacitive touch controller.

Do not confuse it with ESP32-S3-Touch-LCD-4.3, ESP32-S3-Touch-LCD-4B, or another revision. Schematics, I/O expanders, and pin assignments differ between revisions.

## Firmware hardware layer

The implementation is in [`src/board_rev3.cpp`](https://github.com/IlyaSolomka/VictronMonitor/blob/main/src/board_rev3.cpp):

- native RGB565 at 480 × 480;
- 8 MHz pixel clock, approximately 28 Hz refresh;
- two 48-row LVGL DMA buffers;
- GT911 I²C on SDA 15 and SCL 7, interrupt on GPIO 16;
- X coordinate mirrored to match display orientation.

The conservative refresh rate leaves PSRAM bandwidth for BLE processing.

## PSRAM and backlight

At least 4 MB PSRAM must be detected before the display starts. `Board error: OPI PSRAM is unavailable` usually indicates an incorrect board profile, flash/PSRAM mode, or hardware revision.

Rev3 connects `LCD_BL` to the panel power domain. The current firmware cannot adjust physical backlight brightness through PWM.

Schematics, datasheets, examples, and mechanical files are stored under [`docs/waveshare-esp32-s3-touch-lcd-4-sku-28154`](https://github.com/IlyaSolomka/VictronMonitor/tree/main/docs/waveshare-esp32-s3-touch-lcd-4-sku-28154).
