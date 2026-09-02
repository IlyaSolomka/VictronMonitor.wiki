# Compilación y flasheo

> Idiomas: [[Русский|Build-and-flash]] · [[English|EN-Build-and-flash]] · [[Français|FR-Compilation-et-flash]] · **Español**

## Entorno PlatformIO

El proyecto usa Arduino mediante PlatformIO. El entorno predeterminado es `esp32-s3-touch-lcd-4-rev3`, con la placa `esp32s3_120_16_8-qio_opi`, monitor a 115200 baudios, carga a 921600 baudios y particiones `huge_app.csv`.

Dependencias fijadas: Arduino GFX Library 1.6.7, SensorLib 0.2.6, LVGL 8.4.0 y NimBLE-Arduino 2.3.6.

## Comandos

```text
pio run
pio run --target upload
pio device monitor
```

Limpieza:

```text
pio run --target clean
```

Puerto explícito:

```text
pio run --target upload --upload-port COM5
pio device monitor --port COM5
```

## Modo bootloader

Si la carga no comienza, reconecta el USB, prueba otro cable de datos o mantén BOOT, pulsa brevemente RESET y suelta BOOT. Reduce `upload_speed` si la conexión es inestable.

El inicio debe informar sobre heap/PSRAM, I²C/GT911, panel ST7701, LVGL, validación, NimBLE y escaneo pasivo. La ausencia del táctil no detiene la pantalla ni BLE; la ausencia de PSRAM OPI impide iniciar la pantalla, pero no el diagnóstico BLE.
