# Interfaz de usuario y estados

> Idiomas: [[Русский|User-interface]] · [[English|EN-User-interface]] · [[Français|FR-Interface-utilisateur]] · **Español**

La interfaz LVGL 8.4 está diseñada para 480 × 480. Las etiquetas del firmware están actualmente en inglés.

## Distribución

- cabecera `VICTRON BLE` y `SCAN fresh/enabled`;
- nombre configurado del dispositivo;
- tipo, Product ID y RSSI;
- indicador de estado;
- cuatro tarjetas de métricas contextuales;
- navegación `<` / `>` y `DEVICE n OF m`.

| Estado | Significado |
|---|---|
| `SETUP` | No hay dispositivos válidos y activos. |
| `WAITING` | Configurado, pero sin anuncios coincidentes desde el arranque. |
| `LIVE` | Datos recientes sin un estado operativo específico. |
| `STALE` | Último paquete más antiguo que `kStaleAfterMs`. |
| `ALARM` | `error`, `alarm_reason` o `alarm_level` distinto de cero. |
| Estado Victron | Por ejemplo `BULK`, `FLOAT` o `INVERTING`. |

Prioridad: `STALE` → `ALARM` → estado Victron → `LIVE`. Verde indica datos recientes, amarillo datos antiguos, rojo una alarma y azul grisáceo configuración o espera. Siempre se muestra texto junto al color.

En `SCAN n/m`, `m` es el número de entradas activas y `n` el número con datos recientes. Un RSSI menos negativo suele indicar una señal más fuerte.
