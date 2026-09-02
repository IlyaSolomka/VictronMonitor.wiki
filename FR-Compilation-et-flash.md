# Compilation et flash

> Langues : [[Русский|Build-and-flash]] · [[English|EN-Build-and-flash]] · **Français** · [[Español|ES-Compilacion-y-flasheo]]

## Environnement PlatformIO

Le projet utilise Arduino via PlatformIO. L’environnement par défaut est `esp32-s3-touch-lcd-4-rev3`, avec la carte `esp32s3_120_16_8-qio_opi`, un moniteur à 115200 bauds, un téléversement à 921600 bauds et les partitions `huge_app.csv`.

Dépendances figées : Arduino GFX Library 1.6.7, SensorLib 0.2.6, LVGL 8.4.0 et NimBLE-Arduino 2.3.6.

## Commandes

```text
pio run
pio run --target upload
pio device monitor
```

Nettoyage :

```text
pio run --target clean
```

Sélection explicite du port :

```text
pio run --target upload --upload-port COM5
pio device monitor --port COM5
```

## Mode bootloader

Si le téléversement ne démarre pas, reconnectez l’USB, essayez un autre câble de données, ou maintenez BOOT, appuyez brièvement sur RESET, puis relâchez BOOT. Réduisez `upload_speed` si la liaison est instable.

Le journal de démarrage doit signaler heap/PSRAM, I²C/GT911, dalle ST7701, LVGL, validation de la configuration, NimBLE et scan passif. L’absence du tactile ne bloque ni l’affichage ni le BLE ; l’absence de PSRAM OPI bloque l’écran mais pas le diagnostic BLE.
