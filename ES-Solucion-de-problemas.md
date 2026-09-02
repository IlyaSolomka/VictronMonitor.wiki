# Solución de problemas

> Idiomas: [[Русский|Troubleshooting]] · [[English|EN-Troubleshooting]] · [[Français|FR-Depannage]] · **Español**

Empieza con el monitor serie a **115200 baudios**:

```text
pio device monitor
```

## Pantalla negra

Confirma Rev3 SKU 28154 y busca `OPI PSRAM is unavailable` o `RGB panel begin failed`. Usa el `platformio.ini` original, alimentación USB estable y un cable de datos. Sin PSRAM, la pantalla no se inicia deliberadamente.

## Pantalla sin respuesta táctil

Busca `Board: GT911 not found`. Comprueba la revisión, conexión del panel, alimentación y que ningún otro código use I²C GPIO 15/7. La pantalla y BLE pueden seguir funcionando.

## `No devices configured`

Crea `include/config.h`, usa `enabled = true`, 12 dígitos hexadecimales para la MAC y 32 para la clave, y busca `Invalid Victron config at index ...`.

## El dispositivo permanece en `WAITING`

Comprueba Bluetooth e Instant Readout en VictronConnect, vuelve a copiar la MAC Bluetooth y la clave sin espacios ni `0x`, acerca la pantalla, reinicia ambos dispositivos y confirma que el modelo admite Instant Readout.

## Siempre `STALE` o tarjetas `--`

Aumenta `kStaleAfterMs`, reduce distancia y obstáculos metálicos. `--` significa que el campo está ausente o no disponible; compara el tipo con [[Dispositivos y datos compatibles|ES-Dispositivos-y-datos-compatibles]].

## Error de compilación o flasheo

Cierra otros monitores serie, elige el puerto, prueba BOOT/RESET, otro cable y una velocidad menor. Para la compilación, restaura versiones fijadas, ejecuta `pio run --target clean` y revisa la sintaxis de `config.h`.

En una issue pública, elimina siempre direcciones MAC y bind keys.
