# Аппаратная платформа

> Языки: **Русский** · [[English|EN-Hardware]] · [[Français|FR-Materiel]] · [[Español|ES-Hardware]]

## Поддерживаемая плата

Целевая платформа — **Waveshare ESP32-S3-Touch-LCD-4, SKU 28154, аппаратная ревизия 3**:

- ESP32-S3;
- 16 MB flash;
- 8 MB OPI PSRAM;
- 4-дюймовый RGB-дисплей 480 × 480;
- контроллер панели ST7701;
- ёмкостный тачскрин GT911.

Не путайте её с моделями `ESP32-S3-Touch-LCD-4.3`, `ESP32-S3-Touch-LCD-4B` и с Rev1/Rev2/Rev4. Между ревизиями менялись схемы, IO-expander и назначение выводов.

## Аппаратный слой прошивки

Код находится в [`src/board_rev3.cpp`](https://github.com/IlyaSolomka/VictronMonitor/blob/main/src/board_rev3.cpp).

- Разрешение: 480 × 480.
- RGB565, нативный порядок байтов.
- Pixel clock: 8 MHz, примерно 28 Гц.
- Двойной LVGL DMA-буфер: по 48 строк каждый.
- I²C тачскрина: SDA 15, SCL 7.
- GT911 interrupt: GPIO 16.
- Координата X отражается в драйвере для совпадения с ориентацией дисплея.

Частота обновления выбрана с запасом по пропускной способности PSRAM, чтобы одновременная работа BLE не вызывала нестабильность изображения.

## Требование PSRAM

Перед инициализацией экрана код проверяет наличие PSRAM и её объём. Требуется минимум 4 MB. Если OPI PSRAM не обнаружена, аппаратный слой сообщает:

```text
Board error: OPI PSRAM is unavailable; display init skipped
```

Проверьте правильность board profile, режим flash/PSRAM и соответствие реальной ревизии платы.

## Подсветка

В Rev3 подсветка `LCD_BL` связана с доменом питания панели. В текущей реализации нет доступного PWM-управления, поэтому `kScreenBrightnessPercent` пока не изменяет физическую яркость.

## Локальные аппаратные материалы

Репозиторий содержит схемы Rev1–Rev4, даташиты, официальные примеры и механические файлы в каталоге [`docs/waveshare-esp32-s3-touch-lcd-4-sku-28154`](https://github.com/IlyaSolomka/VictronMonitor/tree/main/docs/waveshare-esp32-s3-touch-lcd-4-sku-28154).

Перед аппаратной модификацией обязательно сверяйте маркировку ревизии на самой плате с соответствующей схемой.

## Внешние источники

- [Официальная страница Waveshare](https://www.waveshare.com/esp32-s3-touch-lcd-4.htm)
- [Официальная Wiki Waveshare](https://www.waveshare.com/wiki/ESP32-S3-Touch-LCD-4)
- [Репозиторий Waveshare для актуальных примеров](https://github.com/waveshareteam/ESP32-S3-Touch-LCD-4)
