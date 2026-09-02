# Sécurité et limitations

> Langues : [[Русский|Security-and-limitations]] · [[English|EN-Security-and-limitations]] · **Français** · [[Español|ES-Seguridad-y-limitaciones]]

## La clé de liaison est secrète

Une personne disposant de la clé et d’une réception radio peut potentiellement déchiffrer la télémétrie Instant Readout. Conservez les vraies clés uniquement dans `include/config.h` et ne les publiez jamais dans une issue, une pull request, le Wiki, un chat, une capture ou un journal. `.gitignore` ne protège pas un secret déjà commité.

Le micrologiciel n’utilise ni Wi-Fi ni cloud, ne nécessite aucun compte, ne se connecte pas en BLE et ne commande aucun équipement. Il reçoit uniquement les annonces. Un accès physique à l’ESP32-S3 flashé doit néanmoins être considéré comme un accès aux clés intégrées au binaire.

## Limitations actuelles

- uniquement Waveshare ESP32-S3-Touch-LCD-4 Rev3, SKU 28154 ;
- 16 entrées au maximum ;
- recompilation nécessaire pour modifier la configuration ;
- interface du micrologiciel en anglais ;
- luminosité non réglable sur Rev3 ;
- aucun historique, graphique, journal SD, API distante, OTA ou synchronisation horaire ;
- GX conservé mais non décodé ;
- compteur de paquets rejetés absent de l’interface ;
- une nouvelle donnée peut être perdue si la file non bloquante est pleine.

Ce tableau de bord est un outil d’observation, pas un système de protection. Il ne remplace pas un BMS, une alarme, un instrument certifié ou les consignes du fabricant.
