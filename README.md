# LightSensor + ESP32-CAM

Датчик освещённости (Wemos D1 Mini) + камера ESP32-CAM.
При срабатывании датчика камера делает снимок 160×120,
рассчитывает яркость и контраст, загружает изображение в GitHub Releases
и отправляет метрики в iocontrol.ru по HTTPS.

## Журнал захватов

| Timestamp | Brightness | Contrast | Image URL |
| :--- | :--- | :--- | :--- |
| 2026-12-08 12:00:00 | 150.5 | 200 | [Ссылка](https://github.com/Fevlvi/ESP32-CAM_iocontrol/releases/download/test-manual-1/default.jpg) |
