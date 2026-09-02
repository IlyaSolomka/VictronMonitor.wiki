# Victron Monitor

> Языки: **Русский** · [[English|EN-Home]] · [[Français|FR-Accueil]] · [[Español|ES-Inicio]]

Victron Monitor — автономная панель мониторинга устройств **Victron Energy** для платы **Waveshare ESP32-S3-Touch-LCD-4, SKU 28154, аппаратная ревизия 3**. Прошивка принимает BLE-рекламу Instant Readout, расшифровывает её локально и показывает основные электрические параметры на сенсорном экране 480 × 480.

Проект работает без Wi-Fi, облака и BLE-соединения с устройствами Victron: ESP32-S3 только пассивно слушает рекламные пакеты.

> Прошивка рассчитана именно на 4-дюймовую модель Rev3. Она не предназначена для ESP32-S3-Touch-LCD-4.3, ESP32-S3-Touch-LCD-4B или других аппаратных ревизий без адаптации выводов и драйверов.

## Возможности

- до 16 настроенных устройств Victron;
- фильтрация устройств по Bluetooth MAC-адресу;
- расшифровка Instant Readout с помощью индивидуального 128-битного bind key;
- поддержка опубликованных форматов MPPT, SmartShunt/BMV, инверторов, зарядных устройств, DC-DC, Smart Lithium, Lynx Smart BMS, VE.Bus, Multi RS, Orion XS и других типов;
- четыре контекстных показателя для выбранного устройства;
- статусы `WAITING`, `LIVE`, `STALE`, `ALARM` и рабочие состояния Victron;
- отображение RSSI, Product ID и типа записи;
- сенсорное переключение между устройствами;
- последовательная диагностика на скорости 115200 бод.

## Быстрый маршрут

1. Проверьте совместимость платы в разделе [[Аппаратная платформа|Hardware]].
2. Получите MAC-адрес и bind key в VictronConnect.
3. Создайте `include/config.h` по инструкции [[Настройка устройств|Configuration]].
4. Соберите и загрузите прошивку по инструкции [[Сборка и прошивка|Build-and-flash]].
5. Если устройство остаётся в `WAITING`, откройте [[Диагностика|Troubleshooting]].

## Как устроена документация

- [[Быстрый старт|Quick-start]] — минимальный путь от клонирования до работающего экрана.
- [[Настройка устройств|Configuration]] — все поля конфигурации и правила хранения ключей.
- [[Сборка и прошивка|Build-and-flash]] — PlatformIO, команды и Serial Monitor.
- [[Аппаратная платформа|Hardware]] — дисплей, тачскрин, память и ограничения Rev3.
- [[Поддерживаемые устройства и данные|Supported-devices-and-data]] — типы записей и выводимые метрики.
- [[Архитектура|Architecture]] — поток данных и устройство исходного кода.
- [[Интерфейс и статусы|User-interface]] — элементы экрана и значения статусов.
- [[Диагностика|Troubleshooting]] — типовые проблемы и способы проверки.
- [[Безопасность и ограничения|Security-and-limitations]] — bind key, приватность и границы проекта.

## Важные ссылки

- [Исходный код](https://github.com/IlyaSolomka/VictronMonitor)
- [README](https://github.com/IlyaSolomka/VictronMonitor/blob/main/README.md)
- [Waveshare: страница продукта](https://www.waveshare.com/esp32-s3-touch-lcd-4.htm)
- [Waveshare: официальная Wiki](https://www.waveshare.com/wiki/ESP32-S3-Touch-LCD-4)
- [VictronConnect](https://www.victronenergy.com/support-and-downloads/software#victronconnect-app)

## Лицензия

Проект распространяется на условиях **GNU GPL-3.0-or-later**. Подробности находятся в файлах [LICENSE](https://github.com/IlyaSolomka/VictronMonitor/blob/main/LICENSE) и [NOTICE](https://github.com/IlyaSolomka/VictronMonitor/blob/main/NOTICE).
