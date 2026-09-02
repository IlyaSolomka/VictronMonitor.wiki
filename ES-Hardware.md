# Plataforma de hardware

> Idiomas: [[Русский|Hardware]] · [[English|EN-Hardware]] · [[Français|FR-Materiel]] · **Español**

## Placa compatible

La plataforma objetivo es **Waveshare ESP32-S3-Touch-LCD-4, SKU 28154, Rev3**:

- ESP32-S3;
- 16 MB de flash y 8 MB de OPI PSRAM;
- pantalla RGB de 4 pulgadas y 480 × 480;
- controlador ST7701;
- táctil capacitivo GT911.

No debe confundirse con ESP32-S3-Touch-LCD-4.3, ESP32-S3-Touch-LCD-4B u otra revisión.

## Capa de hardware

El código está en [`src/board_rev3.cpp`](https://github.com/IlyaSolomka/VictronMonitor/blob/main/src/board_rev3.cpp): RGB565 nativo, pixel clock de 8 MHz (~28 Hz), dos buffers DMA LVGL de 48 filas, GT911 en SDA 15/SCL 7 e interrupción GPIO 16. La coordenada X se invierte para coincidir con la orientación.

Deben detectarse al menos 4 MB de PSRAM. `Board error: OPI PSRAM is unavailable` suele indicar un perfil de placa, modo flash/PSRAM o revisión incorrectos.

En Rev3, `LCD_BL` está conectado al dominio de alimentación del panel; el firmware no puede regular físicamente la retroiluminación por PWM.

Los esquemas, hojas de datos, ejemplos y archivos mecánicos están en [`docs/waveshare-esp32-s3-touch-lcd-4-sku-28154`](https://github.com/IlyaSolomka/VictronMonitor/tree/main/docs/waveshare-esp32-s3-touch-lcd-4-sku-28154).
