# Appareils et données pris en charge

> Langues : [[Русский|Supported-devices-and-data]] · [[English|EN-Supported-devices-and-data]] · **Français** · [[Español|ES-Dispositivos-y-datos-compatibles]]

La compatibilité dépend du type d’enregistrement BLE Instant Readout, pas uniquement du nom commercial. Un futur appareil peut fonctionner automatiquement s’il réutilise un format connu.

| Type | Données décodées | Cartes affichées |
|---|---|---|
| Solar charger / MPPT (`0x01`) | état/erreur, tension/courant batterie, rendement du jour, puissance PV, courant de charge | PV, tension batterie, courant de charge, rendement |
| Battery monitor / SmartShunt (`0x02`) | autonomie, tension/courant, SOC, Ah consommés, alarme, auxiliaire | SOC, tension/courant, autonomie |
| Inverter (`0x03`) | état, alarme, tension batterie, VA/tension/courant AC | charge, tension et courant AC, batterie |
| DC-DC converter (`0x04`) | état/erreur, tensions entrée/sortie, motif d’arrêt | tensions ; les courants indisponibles donnent `--` |
| Smart Lithium (`0x05`) | flags, erreur, jusqu’à 8 cellules, tension pack, équilibrage, température | batterie, température, cellule min/max |
| Inverter RS (`0x06`) | état/erreur, batterie, PV, rendement, sortie AC | sortie AC, PV, batterie |
| GX device (`0x07`) | format non publié, payload brut conservé | Product ID, type, taille, compteur |
| AC charger (`0x08`) | état/erreur, trois canaux, température, courant AC | canal 1, courant de charge/AC, température |
| Smart BatteryProtect (`0x09`) | états, erreur, alarmes, tensions | entrée/sortie, état sortie, motif d’arrêt |
| Lynx Smart BMS (`0x0A`) | erreur, autonomie, batterie, avertissement, SOC, Ah, température | SOC, tension/courant, autonomie |
| Multi RS (`0x0B`) | état/erreur, batterie, entrée/sortie AC, PV, rendement | sortie AC, PV, batterie |
| VE.Bus (`0x0C`) | état/erreur, batterie, AC, alarme, température, SOC | sortie AC, PV éventuellement `--`, batterie |
| DC energy meter (`0x0D`) | état, tension/courant, alarme, auxiliaire | tension, courant, auxiliaire, bits d’alarme |
| Orion XS (`0x0F`) | état/erreur, tension/courant entrée/sortie, motif d’arrêt | entrée/sortie tension et courant |
| Test (`0x00`) | uptime, température | uptime, température, type, compteur |

`--` signifie que le champ est absent ou marqué indisponible ; ce n’est pas forcément une panne. Les types inconnus affichent les métadonnées au lieu d’inventer des mesures.

Bluetooth seul ne garantit pas la compatibilité : Instant Readout doit être pris en charge et activé, avec la bonne clé de liaison.
