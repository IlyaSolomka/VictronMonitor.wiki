# Démarrage rapide

> Langues : [[Русский|Quick-start]] · [[English|EN-Quick-start]] · **Français** · [[Español|ES-Inicio-rapido]]

## Prérequis

- Waveshare ESP32-S3-Touch-LCD-4, SKU 28154, **Rev3** ;
- câble USB de données ;
- ordinateur avec [PlatformIO](https://platformio.org/) ;
- appareil Victron avec Bluetooth et Instant Readout activés ;
- adresse MAC Bluetooth et clé de chiffrement de 32 caractères depuis VictronConnect.

## 1. Récupérer le code

```text
git clone https://github.com/IlyaSolomka/VictronMonitor.git
cd VictronMonitor
```

## 2. Créer la configuration locale

Sous Windows :

```text
copy include\config.example.h include\config.h
```

Sous Linux ou macOS :

```text
cp include/config.example.h include/config.h
```

Modifiez `include/config.h` :

```cpp
static constexpr VictronDeviceConfig kDevices[] = {
    {true, "House battery", "AA:BB:CC:DD:EE:FF",
     "00112233445566778899AABBCCDDEEFF"},
};

static constexpr uint32_t kStaleAfterMs = 15000;
static constexpr uint32_t kScreenBrightnessPercent = 100;
```

Ne publiez jamais une vraie clé. `include/config.h` est exclu par `.gitignore`.

## 3. Compiler, téléverser et surveiller

```text
pio run
pio run --target upload
pio device monitor
```

Si nécessaire, indiquez le port avec `--upload-port COM5`. Un paquet reçu produit une ligne similaire à :

```text
Victron[0] type=0x01 product=0xA042 RSSI=-67
```

## 4. Vérifier l’écran

- `SCAN 1/1` : un appareil configuré fournit des données récentes.
- `WAITING` : aucune annonce correspondante reçue.
- `STALE` : données plus anciennes que `kStaleAfterMs`.
- `ALARM` : erreur ou alarme non nulle.

Utilisez `<` et `>` pour naviguer entre les appareils activés. Voir [[Configuration des appareils|FR-Configuration]] pour tous les réglages.
