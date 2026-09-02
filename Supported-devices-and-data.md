# Поддерживаемые устройства и данные

> Языки: **Русский** · [[English|EN-Supported-devices-and-data]] · [[Français|FR-Appareils-et-donnees-pris-en-charge]] · [[Español|ES-Dispositivos-y-datos-compatibles]]

Поддержка определяется типом BLE Instant Readout record, а не маркетинговым названием конкретной модели. Совместимое будущее устройство может заработать автоматически, если использует уже известный формат.

| Тип записи | Основные данные в декодере | Карточки на экране |
|---|---|---|
| Solar charger / MPPT (`0x01`) | состояние, ошибка, напряжение и ток батареи, yield today, PV power, load current | PV power, battery voltage, charge current, yield today |
| Battery monitor / SmartShunt (`0x02`) | time to go, напряжение, ток, SOC, consumed Ah, alarm, aux | SOC, battery voltage, current, time to go |
| Inverter (`0x03`) | состояние, alarm, battery voltage, AC VA, voltage, current | AC load, AC voltage, battery voltage, AC current |
| DC-DC converter (`0x04`) | состояние, ошибка, input/output voltage, off reason | output/input voltage; поля тока могут быть недоступны и показываться как `--` |
| Smart Lithium (`0x05`) | flags, error, до 8 cell voltages, battery voltage, balancer, temperature | battery voltage, temperature, lowest/highest cell |
| Inverter RS (`0x06`) | состояние, ошибка, battery voltage/current, PV power, yield, AC output | AC output, PV power, battery voltage/current |
| GX device (`0x07`) | опубликованной раскладки нет; сохраняется raw payload | Product ID, record type, payload size, counter |
| AC charger (`0x08`) | состояние, ошибка, 3 канала voltage/current, temperature, AC current | channel 1 voltage, charge current, AC current, temperature |
| Smart BatteryProtect (`0x09`) | state, output state, error, alarm/warning/off reason, input/output voltage | input/output voltage, output state, off reason |
| Lynx Smart BMS (`0x0A`) | error, time to go, voltage/current, flags, warning, SOC, consumed Ah, temperature | SOC, battery voltage/current, time to go |
| Multi RS (`0x0B`) | state/error, battery current/voltage, active AC input, AC input/output, PV, yield | AC output, PV power, battery voltage/current |
| VE.Bus (`0x0C`) | state/error, battery current/voltage, AC input/output, alarm level, temperature, SOC | AC output, PV power может быть `--`, battery voltage/current |
| DC energy meter (`0x0D`) | state, voltage/current, alarm, aux | voltage, current, aux input, alarm bits |
| Orion XS (`0x0F`) | state/error, input/output voltage/current, off reason | output/input voltage and current |
| Test (`0x00`) | uptime, temperature | uptime, temperature, record type, counter |

## Значения `--`

`--` означает, что конкретное поле отсутствует или помечено в протоколе как unavailable. Это не обязательно ошибка устройства. Набор данных зависит от типа записи и прошивки самого устройства Victron.

## Неизвестные типы

Для неизвестных типов Dashboard показывает Product ID, числовой record type, размер payload и counter. Это сделано намеренно: прошивка сохраняет метаданные для диагностики, но не интерпретирует неизвестные биты как измерения.

## Рабочие состояния

Если запись содержит `state`, интерфейс может показывать `OFF`, `LOW POWER`, `FAULT`, `BULK`, `ABSORPTION`, `FLOAT`, `STORAGE`, `EQUALIZE`, `PASS THRU`, `INVERTING`, `ASSISTING`, `POWER SUPPLY`, `SUSTAIN` и ряд служебных состояний. Если поле состояния отсутствует, используется общий статус `LIVE`.

## Границы совместимости

- Наличие Bluetooth у устройства не гарантирует Instant Readout.
- Instant Readout должен быть включён в настройках устройства.
- Нужен правильный индивидуальный bind key.
- Некоторые старые прошивки Victron могут передавать другой или неполный набор полей.
- GX record принимается, но его поля не декодируются из-за отсутствия опубликованной раскладки в проекте.

При добавлении нового типа руководствуйтесь [[Архитектурой|Architecture]] и проверяйте масштаб, signedness и sentinel-значения по авторитетному описанию протокола.
