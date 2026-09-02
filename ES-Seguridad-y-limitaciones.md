# Seguridad y limitaciones

> Idiomas: [[Русский|Security-and-limitations]] · [[English|EN-Security-and-limitations]] · [[Français|FR-Securite-et-limitations]] · **Español**

## La bind key es secreta

Quien tenga la clave y recepción de radio podría descifrar la telemetría Instant Readout. Guarda claves reales únicamente en `include/config.h` y no las publiques en issues, pull requests, la Wiki, chats, capturas o registros. `.gitignore` no protege un secreto ya confirmado en Git.

El firmware no usa Wi-Fi ni nube, no requiere cuenta, no se conecta por BLE y no controla equipos. Solo recibe anuncios. Aun así, el acceso físico al ESP32-S3 flasheado debe considerarse acceso a las claves incluidas en el binario.

## Limitaciones actuales

- solo Waveshare ESP32-S3-Touch-LCD-4 Rev3, SKU 28154;
- máximo de 16 entradas;
- la configuración requiere recompilar;
- interfaz del firmware únicamente en inglés;
- el brillo no controla la retroiluminación en Rev3;
- sin historial, gráficos, registro SD, API remota, OTA ni sincronización horaria;
- payload GX conservado pero no decodificado;
- contador de paquetes rechazados no visible;
- un registro nuevo puede perderse si la cola no bloqueante está llena.

Este panel es una ayuda de observación, no un sistema de protección. No sustituye a un BMS, alarmas, instrumentos certificados ni instrucciones del fabricante.
