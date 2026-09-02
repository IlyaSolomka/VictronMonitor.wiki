# Architecture

> Langues : [[Русский|Architecture]] · [[English|EN-Architecture]] · **Français** · [[Español|ES-Arquitectura]]

## Flux de données

```text
Annonce BLE Victron
        ↓
Scanner passif NimBLE
        ↓ filtre MAC + validation manufacturer data
Déchiffrement AES-128-CTR avec la clé de l’appareil
        ↓
Décodeur Instant Readout
        ↓ file FreeRTOS (16 enregistrements)
Boucle principale Arduino
        ↓
Snapshot Dashboard → LVGL → écran RGB ST7701
```

Le micrologiciel n’établit jamais de connexion BLE et n’envoie aucune commande aux équipements Victron.

## Modules

- `src/main.cpp` : initialise Serial, le matériel, Dashboard et Scanner, puis traite la file et LVGL.
- `src/board_rev3.*` : ST7701, dalle RGB, GT911, I²C, buffers DMA et coordonnées tactiles.
- `src/victron/instant_readout.*` : validation, scan, manufacturer data Victron (`0x02E1`), Product Advertisement (`0x10`), suppression des doublons, AES-128-CTR et décodage.
- `src/victron/bit_reader.h` : lecture bornée de champs signés et non signés.
- `src/ui/dashboard.*` : interface 480 × 480, dernier snapshot par appareil, états et mesures.

Les callbacks BLE ne modifient jamais LVGL. Une file FreeRTOS non bloquante de 16 entrées transfère les données vers la boucle principale. Le scanner ne conserve pas tous les annonceurs environnants, évitant une croissance mémoire illimitée.

Le payload déchiffré est limité à 16 octets. Les formats inconnus conservent le type, Product ID, compteur et données brutes sans fabriquer de mesures.

Pour ajouter un format, étendez `RecordType`, `InstantReadout`, `decodePayload()` et `Dashboard::render()`. Une nouvelle carte doit disposer de sa propre couche matérielle.
