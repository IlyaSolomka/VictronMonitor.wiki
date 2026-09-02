# Быстрый старт

> Языки: **Русский** · [[English|EN-Quick-start]] · [[Français|FR-Demarrage-rapide]] · [[Español|ES-Inicio-rapido]]

## Что понадобится

- Waveshare ESP32-S3-Touch-LCD-4, SKU 28154, **Rev3**;
- USB-кабель с передачей данных;
- компьютер с [PlatformIO](https://platformio.org/);
- устройство Victron с включёнными Bluetooth и Instant Readout;
- его Bluetooth MAC-адрес и 32-символьный encryption/bind key из VictronConnect.

## 1. Получите исходный код

```text
git clone https://github.com/IlyaSolomka/VictronMonitor.git
cd VictronMonitor
```

## 2. Создайте локальную конфигурацию

Скопируйте шаблон:

```text
copy include\config.example.h include\config.h
```

На Linux или macOS:

```text
cp include/config.example.h include/config.h
```

Откройте `include/config.h` и замените пример реальными данными:

```cpp
static constexpr VictronDeviceConfig kDevices[] = {
    {true, "House battery", "AA:BB:CC:DD:EE:FF",
     "00112233445566778899AABBCCDDEEFF"},
};

static constexpr uint32_t kStaleAfterMs = 15000;
static constexpr uint32_t kScreenBrightnessPercent = 100;
```

Настоящий bind key нельзя публиковать. `include/config.h` уже включён в `.gitignore`.

## 3. Соберите проект

```text
pio run
```

Среда по умолчанию — `esp32-s3-touch-lcd-4-rev3`; она описана в `platformio.ini`.

## 4. Загрузите прошивку

Подключите плату по USB и выполните:

```text
pio run --target upload
```

Если PlatformIO не определил порт автоматически, укажите его явно:

```text
pio run --target upload --upload-port COM5
```

## 5. Откройте журнал

```text
pio device monitor
```

Нормальный запуск содержит сообщения о PSRAM, GT911, RGB-панели, LVGL и BLE-сканере. После получения пакета появляется строка вида:

```text
Victron[0] type=0x01 product=0xA042 RSSI=-67
```

## 6. Проверьте экран

- `SCAN 1/1` означает, что одно настроенное устройство передаёт свежие данные.
- `WAITING` означает, что подходящий пакет ещё не получен.
- `STALE` означает, что данные старше `kStaleAfterMs`.
- `ALARM` означает ненулевой код ошибки или тревоги в записи Victron.

Для нескольких устройств используйте кнопки `<` и `>` в нижней части экрана.

Детальная настройка: [[Настройка устройств|Configuration]]. Проблемы запуска: [[Диагностика|Troubleshooting]].
