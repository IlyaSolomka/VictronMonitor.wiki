# Interface utilisateur et états

> Langues : [[Русский|User-interface]] · [[English|EN-User-interface]] · **Français** · [[Español|ES-Interfaz-de-usuario]]

L’interface LVGL 8.4 est fixe en 480 × 480. Les libellés du micrologiciel sont actuellement en anglais.

## Organisation

- en-tête `VICTRON BLE` et `SCAN fresh/enabled` ;
- nom configuré de l’appareil ;
- type, Product ID et RSSI ;
- pastille d’état ;
- quatre cartes de mesures contextuelles ;
- navigation `<` / `>` et `DEVICE n OF m`.

| État | Signification |
|---|---|
| `SETUP` | Aucun appareil valide et activé. |
| `WAITING` | Configuré, mais aucune annonce reçue depuis le démarrage. |
| `LIVE` | Données récentes sans état de fonctionnement distinct. |
| `STALE` | Dernier paquet plus ancien que `kStaleAfterMs`. |
| `ALARM` | `error`, `alarm_reason` ou `alarm_level` non nul. |
| État Victron | Par exemple `BULK`, `FLOAT` ou `INVERTING`. |

Priorité : `STALE` → `ALARM` → état Victron → `LIVE`. Le vert indique des données récentes, le jaune des données périmées, le rouge une alarme et le bleu-gris l’attente. Le texte accompagne toujours la couleur.

Dans `SCAN n/m`, `m` est le nombre d’entrées activées et `n` le nombre d’appareils avec des données récentes. Un RSSI moins négatif indique généralement un signal plus fort.
