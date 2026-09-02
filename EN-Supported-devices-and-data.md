# Supported devices and data

> Languages: [[Русский|Supported-devices-and-data]] · **English** · [[Français|FR-Appareils-et-donnees-pris-en-charge]] · [[Español|ES-Dispositivos-y-datos-compatibles]]

Compatibility is determined by the BLE Instant Readout record type, not only by a product's marketing name. A future device can work automatically if it reuses a known record layout.

| Record type | Decoded data | Dashboard cards |
|---|---|---|
| Solar charger / MPPT (`0x01`) | state/error, battery voltage/current, daily yield, PV power, load current | PV power, battery voltage, charge current, daily yield |
| Battery monitor / SmartShunt (`0x02`) | time to go, voltage/current, SOC, consumed Ah, alarm, auxiliary input | SOC, battery voltage/current, time to go |
| Inverter (`0x03`) | state, alarm, battery voltage, AC VA/voltage/current | AC load/voltage/current, battery voltage |
| DC-DC converter (`0x04`) | state/error, input/output voltage, off reason | input/output voltage; unavailable current fields show `--` |
| Smart Lithium (`0x05`) | flags, error, up to 8 cell voltages, pack voltage, balancer, temperature | battery, temperature, lowest/highest cell |
| Inverter RS (`0x06`) | state/error, battery voltage/current, PV, yield, AC output | AC output, PV, battery voltage/current |
| GX device (`0x07`) | no published layout; raw payload retained | Product ID, type, payload size, counter |
| AC charger (`0x08`) | state/error, three channels, temperature, AC current | channel 1, charge current, AC current, temperature |
| Smart BatteryProtect (`0x09`) | state, output state, error, alarm/warning/off reason, voltages | input/output voltage, output state, off reason |
| Lynx Smart BMS (`0x0A`) | error, time to go, voltage/current, warning, SOC, consumed Ah, temperature | SOC, battery voltage/current, time to go |
| Multi RS (`0x0B`) | state/error, battery, AC input/output, PV, yield | AC output, PV, battery voltage/current |
| VE.Bus (`0x0C`) | state/error, battery, AC input/output, alarm, temperature, SOC | AC output, PV may be `--`, battery voltage/current |
| DC energy meter (`0x0D`) | state, voltage/current, alarm, auxiliary input | voltage, current, auxiliary input, alarm bits |
| Orion XS (`0x0F`) | state/error, input/output voltage/current, off reason | input/output voltage and current |
| Test (`0x00`) | uptime and temperature | uptime, temperature, type, counter |

`--` means that a field was missing or marked unavailable by the protocol; it is not necessarily a fault. Unknown record types show Product ID, numeric type, payload size, and counter instead of invented measurements.

When a record contains a state, the UI can show `OFF`, `LOW POWER`, `FAULT`, `BULK`, `ABSORPTION`, `FLOAT`, `STORAGE`, `EQUALIZE`, `PASS THRU`, `INVERTING`, and other Victron states. Otherwise it shows `LIVE`.

Bluetooth alone does not guarantee compatibility: Instant Readout must be supported and enabled, and the correct bind key is required.
