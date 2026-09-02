# User interface and states

> Languages: [[Русский|User-interface]] · **English** · [[Français|FR-Interface-utilisateur]] · [[Español|ES-Interfaz-de-usuario]]

The LVGL 8.4 interface is fixed at 480 × 480. Firmware labels are currently in English.

## Screen layout

- header: `VICTRON BLE` and `SCAN fresh/enabled`;
- configured device name;
- record type, Product ID, and RSSI;
- colored state pill;
- four context-sensitive metric cards;
- `<` / `>` navigation and `DEVICE n OF m`.

| State | Meaning |
|---|---|
| `SETUP` | No valid enabled device. |
| `WAITING` | Configured, but no matching advertisement received since boot. |
| `LIVE` | Fresh data without a separate operating state. |
| `STALE` | Last packet is older than `kStaleAfterMs`; values remain visible. |
| `ALARM` | Non-zero `error`, `alarm_reason`, or `alarm_level`. |
| Operating state | For example `BULK`, `FLOAT`, or `INVERTING`. |

Display priority is `STALE` → `ALARM` → operating state → `LIVE`. Green indicates fresh/normal data, yellow stale data, red an alarm, and blue-gray setup or waiting. Text accompanies every color.

In `SCAN n/m`, `m` is the number of enabled configurations and `n` is the number with a packet newer than the stale timeout. Navigation skips disabled entries.

RSSI is an approximate received signal level. A less negative value usually indicates stronger reception: `-55 dBm` is stronger than `-85 dBm`.
