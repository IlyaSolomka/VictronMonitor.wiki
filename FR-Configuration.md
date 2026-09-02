# Configuration des appareils

> Langues : [[Русский|Configuration]] · [[English|EN-Configuration]] · **Français** · [[Español|ES-Configuracion]]

La configuration est compilée dans `include/config.h`. La version actuelle ne propose ni configuration web, ni provisionnement Wi-Fi, ni stockage NVS des paramètres.

## Obtenir les détails Instant Readout

Pour chaque appareil, ouvrez VictronConnect puis **Product info → Instant readout details**. Activez Bluetooth et Instant Readout, puis copiez l’adresse MAC Bluetooth et la clé de chiffrement de 32 caractères.

```cpp
static constexpr VictronDeviceConfig kDevices[] = {
    // activé, nom affiché, MAC Bluetooth, clé de liaison 128 bits
    {true, "House battery", "AA:BB:CC:DD:EE:FF",
     "00112233445566778899AABBCCDDEEFF"},
    {true, "Solar charger", "11:22:33:44:55:66",
     "FFEEDDCCBBAA99887766554433221100"},
};
```

| Champ | Signification |
|---|---|
| `enabled` | `true` inclut l’appareil ; `false` l’exclut du scan et de la navigation. |
| `name` | Nom affiché ; les noms longs sont tronqués. |
| `mac` | Adresse MAC Bluetooth : exactement 12 chiffres hexadécimaux, séparateurs et casse ignorés. |
| `bind_key_hex` | Exactement 32 caractères hexadécimaux. |

Le scanner accepte au maximum **16 entrées**. Une MAC ou une clé invalide désactive seulement l’entrée concernée et affiche `Invalid Victron config at index ...`.

## Délai de fraîcheur

```cpp
static constexpr uint32_t kStaleAfterMs = 15000;
```

La valeur est en millisecondes. Après ce délai, les dernières valeurs restent visibles avec l’étiquette `STALE`.

## Luminosité

```cpp
static constexpr uint32_t kScreenBrightnessPercent = 100;
```

L’API accepte 0–100, mais la Rev3 relie `LCD_BL` à l’alimentation de la dalle sans broche PWM exploitable. `setBrightness()` ne modifie donc pas encore la luminosité réelle.

## Protection des clés

Conservez les clés réelles uniquement dans `include/config.h`, vérifiez les changements avant chaque commit et ne placez jamais de clé dans un README, une issue, une capture, un journal ou le Wiki. Voir [[Sécurité et limitations|FR-Securite-et-limitations]].
