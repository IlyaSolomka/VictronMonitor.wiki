# Device configuration

> Languages: [[Русский|Configuration]] · **English** · [[Français|FR-Configuration]] · [[Español|ES-Configuracion]]

Configuration is compiled into `include/config.h`. The current release has no web setup, Wi-Fi provisioning, or NVS configuration storage.

## Obtain Instant Readout details

For every device, open VictronConnect and go to **Product info → Instant readout details**. Enable Bluetooth and Instant Readout, then copy the Bluetooth MAC address and the 32-character encryption key.

```cpp
static constexpr VictronDeviceConfig kDevices[] = {
    // enabled, display name, Bluetooth MAC, 128-bit bind key
    {true, "House battery", "AA:BB:CC:DD:EE:FF",
     "00112233445566778899AABBCCDDEEFF"},
    {true, "Solar charger", "11:22:33:44:55:66",
     "FFEEDDCCBBAA99887766554433221100"},
};
```

| Field | Meaning |
|---|---|
| `enabled` | `true` includes the device; `false` removes it from scanning and navigation. |
| `name` | Display name. Long names are shortened with an ellipsis. |
| `mac` | Bluetooth MAC. Separators and letter case are ignored, but exactly 12 hex digits are required. |
| `bind_key_hex` | Exactly 32 hexadecimal characters. |

The scanner accepts at most **16 entries**. An invalid MAC or key disables only that entry and prints `Invalid Victron config at index ...`.

## Freshness timeout

```cpp
static constexpr uint32_t kStaleAfterMs = 15000;
```

The value is in milliseconds. The last values remain visible after the timeout but receive a `STALE` label. Increase it when advertisements are infrequent or reception is difficult.

## Brightness

```cpp
static constexpr uint32_t kScreenBrightnessPercent = 100;
```

The API accepts 0–100, but Rev3 ties `LCD_BL` to the panel power domain and exposes no usable PWM backlight pin. Consequently, `setBrightness()` is currently a no-op retained for future board revisions.

## Key safety

- Keep real keys only in local `include/config.h`.
- Check `git status` and `git diff --cached` before committing.
- Never put keys in README, issues, screenshots, logs, or Wiki pages.
- Treat a key committed to a public repository as compromised.

See [[Security and limitations|EN-Security-and-limitations]].
