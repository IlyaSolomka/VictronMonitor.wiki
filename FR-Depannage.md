# Dépannage

> Langues : [[Русский|Troubleshooting]] · [[English|EN-Troubleshooting]] · **Français** · [[Español|ES-Solucion-de-problemas]]

Commencez par le moniteur série à **115200 bauds** :

```text
pio device monitor
```

## Écran noir

Confirmez Rev3 SKU 28154 et cherchez `OPI PSRAM is unavailable` ou `RGB panel begin failed`. Utilisez le `platformio.ini` d’origine, une alimentation stable et un câble de données. Sans PSRAM, l’écran ne démarre volontairement pas.

## Affichage sans tactile

Cherchez `Board: GT911 not found`. Vérifiez la révision, la connexion de la dalle, l’alimentation et l’absence d’un autre usage des GPIO I²C 15/7. L’affichage et le BLE peuvent continuer.

## `No devices configured`

Créez `include/config.h`, mettez `enabled = true`, utilisez 12 chiffres hexadécimaux pour la MAC et 32 pour la clé, puis cherchez `Invalid Victron config at index ...`.

## L’appareil reste en `WAITING`

Vérifiez Bluetooth et Instant Readout dans VictronConnect, recopiez la MAC Bluetooth et la clé sans espaces ni `0x`, rapprochez l’écran, redémarrez les appareils et confirmez la prise en charge d’Instant Readout.

## Toujours `STALE` ou cartes `--`

Augmentez `kStaleAfterMs`, réduisez la distance et les écrans métalliques. `--` indique un champ absent ou indisponible ; comparez le type avec [[Appareils et données pris en charge|FR-Appareils-et-donnees-pris-en-charge]].

## Échec de compilation ou de flash

Fermez les autres moniteurs série, choisissez le port, essayez BOOT/RESET, un autre câble et une vitesse réduite. Pour la compilation, restaurez les versions figées, exécutez `pio run --target clean` et vérifiez la syntaxe de `config.h`.

Dans une issue publique, retirez toujours les adresses MAC et les clés.
