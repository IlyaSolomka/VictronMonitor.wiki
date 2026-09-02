# Inicio rápido

> Idiomas: [[Русский|Quick-start]] · [[English|EN-Quick-start]] · [[Français|FR-Demarrage-rapide]] · **Español**

## Requisitos

- Waveshare ESP32-S3-Touch-LCD-4, SKU 28154, **Rev3**;
- cable USB de datos;
- ordenador con [PlatformIO](https://platformio.org/);
- dispositivo Victron con Bluetooth e Instant Readout activados;
- dirección MAC Bluetooth y clave de cifrado de 32 caracteres desde VictronConnect.

## 1. Obtén el código

```text
git clone https://github.com/IlyaSolomka/VictronMonitor.git
cd VictronMonitor
```

## 2. Crea la configuración local

En Windows:

```text
copy include\config.example.h include\config.h
```

En Linux o macOS:

```text
cp include/config.example.h include/config.h
```

Edita `include/config.h`:

```cpp
static constexpr VictronDeviceConfig kDevices[] = {
    {true, "House battery", "AA:BB:CC:DD:EE:FF",
     "00112233445566778899AABBCCDDEEFF"},
};

static constexpr uint32_t kStaleAfterMs = 15000;
static constexpr uint32_t kScreenBrightnessPercent = 100;
```

No publiques nunca una bind key real. `include/config.h` ya está excluido por `.gitignore`.

## 3. Compila, carga y supervisa

```text
pio run
pio run --target upload
pio device monitor
```

Si hace falta, selecciona el puerto con `--upload-port COM5`. Un paquete recibido correctamente genera una línea similar a:

```text
Victron[0] type=0x01 product=0xA042 RSSI=-67
```

## 4. Comprueba la pantalla

- `SCAN 1/1`: un dispositivo configurado tiene datos recientes.
- `WAITING`: aún no se ha recibido un anuncio coincidente.
- `STALE`: los datos superan `kStaleAfterMs`.
- `ALARM`: el registro contiene un error o alarma.

Usa `<` y `>` para navegar entre dispositivos activos. Consulta [[Configuración de dispositivos|ES-Configuracion]] para todos los ajustes.
