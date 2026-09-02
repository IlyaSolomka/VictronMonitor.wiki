# Configuración de dispositivos

> Idiomas: [[Русский|Configuration]] · [[English|EN-Configuration]] · [[Français|FR-Configuration]] · **Español**

La configuración se compila en `include/config.h`. La versión actual no incluye configuración web, aprovisionamiento Wi-Fi ni almacenamiento NVS de parámetros.

## Obtener los datos de Instant Readout

Para cada dispositivo, abre VictronConnect y ve a **Product info → Instant readout details**. Activa Bluetooth e Instant Readout y copia la dirección MAC Bluetooth y la clave de cifrado de 32 caracteres.

```cpp
static constexpr VictronDeviceConfig kDevices[] = {
    // activado, nombre, MAC Bluetooth, bind key de 128 bits
    {true, "House battery", "AA:BB:CC:DD:EE:FF",
     "00112233445566778899AABBCCDDEEFF"},
    {true, "Solar charger", "11:22:33:44:55:66",
     "FFEEDDCCBBAA99887766554433221100"},
};
```

| Campo | Significado |
|---|---|
| `enabled` | `true` incluye el dispositivo; `false` lo excluye del escaneo y navegación. |
| `name` | Nombre mostrado; los nombres largos se recortan. |
| `mac` | MAC Bluetooth con exactamente 12 dígitos hexadecimales; se ignoran separadores y mayúsculas. |
| `bind_key_hex` | Exactamente 32 caracteres hexadecimales. |

El escáner admite hasta **16 entradas**. Una MAC o clave no válida desactiva solo esa entrada y muestra `Invalid Victron config at index ...`.

## Tiempo de vigencia

```cpp
static constexpr uint32_t kStaleAfterMs = 15000;
```

El valor está en milisegundos. Después del límite, los últimos valores siguen visibles con la etiqueta `STALE`.

## Brillo

```cpp
static constexpr uint32_t kScreenBrightnessPercent = 100;
```

La API acepta 0–100, pero Rev3 conecta `LCD_BL` al dominio de alimentación del panel y no ofrece un pin PWM utilizable. Por ello, `setBrightness()` aún no cambia el brillo físico.

## Protección de claves

Guarda las claves reales solo en `include/config.h`, revisa los cambios antes de cada commit y no pongas una clave en README, issues, capturas, registros o la Wiki. Consulta [[Seguridad y limitaciones|ES-Seguridad-y-limitaciones]].
