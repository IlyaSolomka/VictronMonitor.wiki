# Security and limitations

> Languages: [[Русский|Security-and-limitations]] · **English** · [[Français|FR-Securite-et-limitations]] · [[Español|ES-Seguridad-y-limitaciones]]

## The bind key is secret

Anyone with the bind key and radio reception may be able to decrypt Instant Readout telemetry. Store real keys only in local `include/config.h`; never include them in issues, pull requests, Wiki pages, chats, screenshots, or logs. `.gitignore` does not protect a secret that has already been committed.

The firmware uses no Wi-Fi or cloud, requires no account, does not connect to Victron over BLE, and cannot control electrical equipment. It only receives advertisements and displays telemetry. Physical access to a flashed ESP32-S3 should nevertheless be treated as access to keys embedded in the binary.

## Current limitations

- only Waveshare ESP32-S3-Touch-LCD-4 Rev3, SKU 28154;
- at most 16 configuration entries;
- configuration requires rebuilding;
- firmware UI labels are English only;
- brightness setting does not control the Rev3 backlight;
- no history, charts, SD logging, remote API, OTA, or clock synchronization;
- no source authentication beyond MAC, packet structure, and bind key;
- GX payload is retained but not decoded;
- rejected packet count is not shown in the UI;
- a new record can be dropped if the non-blocking queue is full.

This dashboard is an observation aid, not a protection system. It does not replace BMS protections, alarms, certified instruments, or manufacturer instructions.

Safe public bug reports include the Victron model/firmware, record type, Product ID, monitor commit, and sanitized logs. Never attach a populated `config.h`.
