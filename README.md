# LightSensor + ESP32-CAM

Датчик освещённости (Wemos D1 Mini) + камера ESP32-CAM.
При срабатывании датчика камера делает снимок 160×120,
рассчитывает яркость и контраст, загружает изображение в GitHub Releases
и отправляет метрики в iocontrol.ru по HTTPS.

## Журнал захватов

| Timestamp | Brightness | Contrast | Image URL |
| :--- | :--- | :--- | :--- |
