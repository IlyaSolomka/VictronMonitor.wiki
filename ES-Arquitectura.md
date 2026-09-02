# Arquitectura

> Idiomas: [[Русский|Architecture]] · [[English|EN-Architecture]] · [[Français|FR-Architecture]] · **Español**

## Flujo de datos

```text
Anuncio BLE de Victron
        ↓
Escáner pasivo NimBLE
        ↓ filtro MAC + validación de manufacturer data
Descifrado AES-128-CTR con la clave del dispositivo
        ↓
Decodificador Instant Readout
        ↓ cola FreeRTOS (16 registros)
Bucle principal Arduino
        ↓
Snapshot Dashboard → LVGL → pantalla RGB ST7701
```

El firmware nunca establece una conexión BLE ni envía comandos al equipo Victron.

## Módulos

- `src/main.cpp`: inicializa Serial, hardware, Dashboard y Scanner; procesa la cola y LVGL.
- `src/board_rev3.*`: ST7701, panel RGB, GT911, I²C, buffers DMA y coordenadas táctiles.
- `src/victron/instant_readout.*`: validación, escaneo, manufacturer data Victron (`0x02E1`), Product Advertisement (`0x10`), eliminación de duplicados, AES-128-CTR y decodificación.
- `src/victron/bit_reader.h`: lectura con límites de campos con y sin signo.
- `src/ui/dashboard.*`: interfaz 480 × 480, último snapshot por dispositivo, estados y métricas.

Los callbacks BLE nunca modifican LVGL. Una cola FreeRTOS no bloqueante de 16 entradas transfiere datos al bucle principal. El escáner no conserva todos los anunciantes cercanos, evitando un crecimiento de memoria ilimitado.

El payload descifrado se limita a 16 bytes. Los formatos desconocidos conservan tipo, Product ID, contador y datos raw sin inventar métricas.

Para añadir un formato, amplía `RecordType`, `InstantReadout`, `decodePayload()` y `Dashboard::render()`. Una placa nueva debe tener su propia capa de hardware.
