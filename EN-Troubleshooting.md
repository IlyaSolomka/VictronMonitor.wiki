# Troubleshooting

> Languages: [[Русский|Troubleshooting]] · **English** · [[Français|FR-Depannage]] · [[Español|ES-Solucion-de-problemas]]

Start with Serial Monitor at **115200 baud**:

```text
pio device monitor
```

## Blank screen

Confirm Rev3 SKU 28154 and look for `OPI PSRAM is unavailable` or `RGB panel begin failed`. Use the original `platformio.ini`, stable USB power, and a data cable. Missing PSRAM deliberately prevents display startup.

## Display works, touch does not

Look for `Board: GT911 not found`. Check the board revision, panel connection, power, and that no other code uses I²C GPIO 15/7. Display and BLE can continue without touch.

## `No devices configured`

- Create `include/config.h`, not just an edited example.
- Set the entry to `enabled = true`.
- Use 12 hex digits for MAC and exactly 32 for the key.
- Check for `Invalid Victron config at index ...`.

## Device stays in `WAITING`

Verify Bluetooth and Instant Readout in VictronConnect, copy the Bluetooth MAC rather than another interface address, and copy the key without spaces or `0x`. Move the display closer, restart both devices, and confirm that the Victron model supports Instant Readout.

## Always `STALE`

Increase `kStaleAfterMs`, reduce distance and metal shielding, and verify the Victron device's power and Bluetooth settings.

## Cards show `--`

The field is absent or marked unavailable. Compare the record type with [[Supported devices and data|EN-Supported-devices-and-data]].

## Upload or build fails

Close other serial monitors, select the port explicitly, try BOOT/RESET, use a better cable, and lower `upload_speed` if required. For build failures, restore pinned dependencies, run `pio run --target clean`, and check `config.h` syntax.

When opening an issue, include logs, board revision, build result, and Victron model, but remove MAC addresses and bind keys.
