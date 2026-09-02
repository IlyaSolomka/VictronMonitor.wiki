# Architecture

> Languages: [[Русский|Architecture]] · **English** · [[Français|FR-Architecture]] · [[Español|ES-Arquitectura]]

## Data flow

```text
Victron BLE advertisement
        ↓
NimBLE passive scanner
        ↓ MAC filter + manufacturer frame validation
AES-128-CTR decryption with the device bind key
        ↓
Instant Readout decoder
        ↓ FreeRTOS queue (16 records)
Arduino main loop
        ↓
Dashboard snapshot → LVGL → ST7701 RGB display
```

The firmware never establishes a BLE connection and sends no commands to Victron equipment.

## Modules

- `src/main.cpp`: initializes Serial, hardware, Dashboard, and Scanner; drains the queue and runs LVGL.
- `src/board_rev3.*`: ST7701, RGB panel, GT911, I²C, DMA buffers, and touch coordinates.
- `src/victron/instant_readout.*`: validates configuration, scans BLE, parses Victron manufacturer data (`0x02E1`), accepts Product Advertisement (`0x10`), removes duplicate counters, decrypts AES-128-CTR, and decodes records.
- `src/victron/bit_reader.h`: bounds-checked signed and unsigned bit-field reads.
- `src/ui/dashboard.*`: fixed 480 × 480 layout, last snapshot per device, states, and context-sensitive metrics.

BLE callbacks never modify LVGL directly. Decoded records cross a non-blocking 16-entry FreeRTOS queue and are rendered from the main loop. The scanner does not retain every surrounding advertiser (`setMaxResults(0)`), preventing unbounded memory growth during continuous scanning.

The decrypted payload is capped at 16 bytes. Unknown layouts preserve type, Product ID, counter, and raw decrypted bytes without inventing metrics.

Packets are rejected for an unmatched MAC, malformed manufacturer data, wrong advertisement type, key check failure, AES failure, or a payload too short for its record type. Duplicate counters are ignored per device.

To add a format, extend `RecordType`, `InstantReadout`, `decodePayload()`, and `Dashboard::render()`. Add a separate hardware layer for a new board revision.
