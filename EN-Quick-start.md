# Quick start

> Languages: [[Русский|Quick-start]] · **English** · [[Français|FR-Demarrage-rapide]] · [[Español|ES-Inicio-rapido]]

## Requirements

- Waveshare ESP32-S3-Touch-LCD-4, SKU 28154, **Rev3**;
- a USB data cable;
- a computer with [PlatformIO](https://platformio.org/);
- a Victron device with Bluetooth and Instant Readout enabled;
- its Bluetooth MAC address and 32-character encryption/bind key from VictronConnect.

## 1. Get the source

```text
git clone https://github.com/IlyaSolomka/VictronMonitor.git
cd VictronMonitor
```

## 2. Create the local configuration

Windows:

```text
copy include\config.example.h include\config.h
```

Linux or macOS:

```text
cp include/config.example.h include/config.h
```

Edit `include/config.h`:

```cpp
static constexpr VictronDeviceConfig kDevices[] = {
    {true, "House battery", "AA:BB:CC:DD:EE:FF",
     "00112233445566778899AABBCCDDEEFF"},
};

static constexpr uint32_t kStaleAfterMs = 15000;
static constexpr uint32_t kScreenBrightnessPercent = 100;
```

Never publish a real bind key. `include/config.h` is already excluded by `.gitignore`.

## 3. Build, upload, and monitor

```text
pio run
pio run --target upload
pio device monitor
```

If PlatformIO does not select the correct port, add `--upload-port COM5` and use the actual port name.

A successfully received packet produces a line similar to:

```text
Victron[0] type=0x01 product=0xA042 RSSI=-67
```

## 4. Check the screen

- `SCAN 1/1`: one configured device has fresh data.
- `WAITING`: no matching advertisement has arrived yet.
- `STALE`: the latest values are older than `kStaleAfterMs`.
- `ALARM`: the record contains a non-zero error or alarm.

Use `<` and `>` to move between enabled devices. For all options, see [[Device configuration|EN-Configuration]].
