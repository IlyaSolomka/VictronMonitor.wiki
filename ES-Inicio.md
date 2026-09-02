# Victron Monitor

> Idiomas: [[Русский|Home]] · [[English|EN-Home]] · [[Français|FR-Accueil]] · **Español**

Victron Monitor es un panel autónomo para dispositivos **Victron Energy**, creado para la **Waveshare ESP32-S3-Touch-LCD-4, SKU 28154, revisión de hardware 3**. El firmware recibe anuncios BLE Instant Readout, los descifra localmente y muestra los principales valores eléctricos en la pantalla táctil de 480 × 480.

No necesita Wi-Fi, servicios en la nube ni una conexión BLE con el dispositivo Victron: el ESP32-S3 solo escucha anuncios de forma pasiva.

> Este firmware está diseñado para el modelo de 4 pulgadas Rev3. No es compatible con ESP32-S3-Touch-LCD-4.3, ESP32-S3-Touch-LCD-4B ni otras revisiones sin adaptar pines y controladores.

## Funciones

- hasta 16 dispositivos Victron configurados;
- filtrado por dirección MAC Bluetooth;
- descifrado con una bind key individual de 128 bits;
- formatos publicados para MPPT, SmartShunt/BMV, inversores, cargadores, DC-DC, Smart Lithium, Lynx Smart BMS, VE.Bus, Multi RS, Orion XS y otros tipos;
- cuatro métricas contextuales por dispositivo;
- estados `WAITING`, `LIVE`, `STALE`, `ALARM` y estados operativos Victron;
- RSSI, Product ID y tipo de registro;
- navegación táctil;
- diagnóstico serie a 115200 baudios.

## Primeros pasos

1. Comprueba la placa en [[Plataforma de hardware|ES-Hardware]].
2. Obtén la dirección MAC y la clave en VictronConnect.
3. Crea `include/config.h` siguiendo [[Configuración de dispositivos|ES-Configuracion]].
4. Sigue [[Compilación y flasheo|ES-Compilacion-y-flasheo]].
5. Si el dispositivo permanece en `WAITING`, consulta [[Solución de problemas|ES-Solucion-de-problemas]].

## Documentación

- [[Inicio rápido|ES-Inicio-rapido]]
- [[Configuración de dispositivos|ES-Configuracion]]
- [[Compilación y flasheo|ES-Compilacion-y-flasheo]]
- [[Plataforma de hardware|ES-Hardware]]
- [[Dispositivos y datos compatibles|ES-Dispositivos-y-datos-compatibles]]
- [[Arquitectura|ES-Arquitectura]]
- [[Interfaz y estados|ES-Interfaz-de-usuario]]
- [[Solución de problemas|ES-Solucion-de-problemas]]
- [[Seguridad y limitaciones|ES-Seguridad-y-limitaciones]]

## Enlaces y licencia

- [Código fuente](https://github.com/IlyaSolomka/VictronMonitor)
- [README](https://github.com/IlyaSolomka/VictronMonitor/blob/main/README.md)
- [Página del producto Waveshare](https://www.waveshare.com/esp32-s3-touch-lcd-4.htm)
- [Documentación de Waveshare](https://www.waveshare.com/wiki/ESP32-S3-Touch-LCD-4)
- [VictronConnect](https://www.victronenergy.com/support-and-downloads/software#victronconnect-app)

El proyecto se distribuye bajo **GNU GPL-3.0-or-later**. Consulta [LICENSE](https://github.com/IlyaSolomka/VictronMonitor/blob/main/LICENSE) y [NOTICE](https://github.com/IlyaSolomka/VictronMonitor/blob/main/NOTICE).
