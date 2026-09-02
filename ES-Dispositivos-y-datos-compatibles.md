# Dispositivos y datos compatibles

> Idiomas: [[Русский|Supported-devices-and-data]] · [[English|EN-Supported-devices-and-data]] · [[Français|FR-Appareils-et-donnees-pris-en-charge]] · **Español**

La compatibilidad depende del tipo de registro BLE Instant Readout, no solo del nombre comercial. Un dispositivo futuro puede funcionar automáticamente si reutiliza un formato conocido.

| Tipo | Datos decodificados | Tarjetas mostradas |
|---|---|---|
| Solar charger / MPPT (`0x01`) | estado/error, tensión/corriente de batería, rendimiento diario, potencia PV, carga | PV, tensión, corriente de carga, rendimiento |
| Battery monitor / SmartShunt (`0x02`) | autonomía, tensión/corriente, SOC, Ah consumidos, alarma, auxiliar | SOC, tensión/corriente, autonomía |
| Inverter (`0x03`) | estado, alarma, batería, VA/tensión/corriente AC | carga, tensión y corriente AC, batería |
| DC-DC converter (`0x04`) | estado/error, tensión de entrada/salida, motivo de apagado | tensiones; corrientes no disponibles como `--` |
| Smart Lithium (`0x05`) | flags, error, hasta 8 celdas, tensión total, balanceo, temperatura | batería, temperatura, celda mínima/máxima |
| Inverter RS (`0x06`) | estado/error, batería, PV, rendimiento, salida AC | salida AC, PV, batería |
| GX device (`0x07`) | formato no publicado; payload raw conservado | Product ID, tipo, tamaño, contador |
| AC charger (`0x08`) | estado/error, tres canales, temperatura, corriente AC | canal 1, corriente de carga/AC, temperatura |
| Smart BatteryProtect (`0x09`) | estados, error, alarmas, tensiones | entrada/salida, estado de salida, motivo de apagado |
| Lynx Smart BMS (`0x0A`) | error, autonomía, batería, avisos, SOC, Ah, temperatura | SOC, tensión/corriente, autonomía |
| Multi RS (`0x0B`) | estado/error, batería, entrada/salida AC, PV, rendimiento | salida AC, PV, batería |
| VE.Bus (`0x0C`) | estado/error, batería, AC, alarma, temperatura, SOC | salida AC, PV puede ser `--`, batería |
| DC energy meter (`0x0D`) | estado, tensión/corriente, alarma, auxiliar | tensión, corriente, auxiliar, bits de alarma |
| Orion XS (`0x0F`) | estado/error, tensión/corriente de entrada/salida, motivo | entrada/salida tensión y corriente |
| Test (`0x00`) | uptime, temperatura | uptime, temperatura, tipo, contador |

`--` indica que un campo no existe o está marcado como no disponible; no implica necesariamente una avería. Los tipos desconocidos muestran metadatos en lugar de inventar mediciones.

Bluetooth por sí solo no garantiza compatibilidad: Instant Readout debe estar soportado y activado, y se necesita la bind key correcta.
