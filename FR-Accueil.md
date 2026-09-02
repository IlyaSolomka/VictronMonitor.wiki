# Victron Monitor

> Langues : [[Русский|Home]] · [[English|EN-Home]] · **Français** · [[Español|ES-Inicio]]

Victron Monitor est un tableau de bord autonome pour les appareils **Victron Energy**, conçu pour le **Waveshare ESP32-S3-Touch-LCD-4, SKU 28154, révision matérielle 3**. Le micrologiciel reçoit les annonces BLE Instant Readout, les déchiffre localement et affiche les principales valeurs électriques sur l’écran tactile 480 × 480.

Aucun Wi-Fi, service cloud ou connexion BLE à l’appareil Victron n’est nécessaire : l’ESP32-S3 écoute passivement les annonces.

> Ce micrologiciel cible le modèle 4 pouces Rev3. Il n’est pas destiné à l’ESP32-S3-Touch-LCD-4.3, l’ESP32-S3-Touch-LCD-4B ou une autre révision sans adaptation des broches et des pilotes.

## Fonctionnalités

- jusqu’à 16 appareils Victron configurés ;
- filtrage par adresse MAC Bluetooth ;
- déchiffrement avec une clé de liaison individuelle de 128 bits ;
- formats publiés pour MPPT, SmartShunt/BMV, onduleurs, chargeurs, DC-DC, Smart Lithium, Lynx Smart BMS, VE.Bus, Multi RS, Orion XS et autres types ;
- quatre mesures contextuelles par appareil ;
- états `WAITING`, `LIVE`, `STALE`, `ALARM` et états de fonctionnement Victron ;
- RSSI, Product ID et type d’enregistrement ;
- navigation tactile ;
- diagnostic série à 115200 bauds.

## Pour commencer

1. Vérifiez la carte dans [[Plateforme matérielle|FR-Materiel]].
2. Récupérez l’adresse MAC et la clé dans VictronConnect.
3. Créez `include/config.h` avec [[Configuration des appareils|FR-Configuration]].
4. Suivez [[Compilation et flash|FR-Compilation-et-flash]].
5. Si l’appareil reste en `WAITING`, consultez [[Dépannage|FR-Depannage]].

## Documentation

- [[Démarrage rapide|FR-Demarrage-rapide]]
- [[Configuration des appareils|FR-Configuration]]
- [[Compilation et flash|FR-Compilation-et-flash]]
- [[Plateforme matérielle|FR-Materiel]]
- [[Appareils et données pris en charge|FR-Appareils-et-donnees-pris-en-charge]]
- [[Architecture|FR-Architecture]]
- [[Interface et états|FR-Interface-utilisateur]]
- [[Dépannage|FR-Depannage]]
- [[Sécurité et limitations|FR-Securite-et-limitations]]

## Liens et licence

- [Code source](https://github.com/IlyaSolomka/VictronMonitor)
- [README](https://github.com/IlyaSolomka/VictronMonitor/blob/main/README.md)
- [Page produit Waveshare](https://www.waveshare.com/esp32-s3-touch-lcd-4.htm)
- [Documentation Waveshare](https://www.waveshare.com/wiki/ESP32-S3-Touch-LCD-4)
- [VictronConnect](https://www.victronenergy.com/support-and-downloads/software#victronconnect-app)

Le projet est distribué sous licence **GNU GPL-3.0-or-later**. Voir [LICENSE](https://github.com/IlyaSolomka/VictronMonitor/blob/main/LICENSE) et [NOTICE](https://github.com/IlyaSolomka/VictronMonitor/blob/main/NOTICE).
