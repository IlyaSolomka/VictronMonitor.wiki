# Plateforme matérielle

> Langues : [[Русский|Hardware]] · [[English|EN-Hardware]] · **Français** · [[Español|ES-Hardware]]

## Carte prise en charge

La cible est le **Waveshare ESP32-S3-Touch-LCD-4, SKU 28154, Rev3** :

- ESP32-S3 ;
- 16 Mo de flash et 8 Mo de PSRAM OPI ;
- écran RGB 4 pouces 480 × 480 ;
- contrôleur de dalle ST7701 ;
- tactile capacitif GT911.

Ne pas confondre avec l’ESP32-S3-Touch-LCD-4.3, l’ESP32-S3-Touch-LCD-4B ou une autre révision.

## Couche matérielle

Le code se trouve dans [`src/board_rev3.cpp`](https://github.com/IlyaSolomka/VictronMonitor/blob/main/src/board_rev3.cpp) : RGB565 natif, pixel clock 8 MHz (~28 Hz), deux buffers DMA LVGL de 48 lignes, GT911 sur SDA 15/SCL 7 et interruption GPIO 16. La coordonnée X est inversée pour correspondre à l’orientation de l’écran.

Au moins 4 Mo de PSRAM doivent être détectés. `Board error: OPI PSRAM is unavailable` indique généralement un profil de carte, un mode flash/PSRAM ou une révision incorrecte.

Sur Rev3, `LCD_BL` est relié au domaine d’alimentation de la dalle ; le micrologiciel ne peut pas régler physiquement le rétroéclairage par PWM.

Les schémas, fiches techniques, exemples et fichiers mécaniques sont dans [`docs/waveshare-esp32-s3-touch-lcd-4-sku-28154`](https://github.com/IlyaSolomka/VictronMonitor/tree/main/docs/waveshare-esp32-s3-touch-lcd-4-sku-28154).
