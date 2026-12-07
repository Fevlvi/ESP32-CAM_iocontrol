# LightSensor + ESP32-CAM

Датчик освещённости (Wemos D1 Mini) + камера ESP32-CAM.
При срабатывании датчика камера делает снимок 160×120,
рассчитывает яркость и контраст, загружает изображение в GitHub Releases
и отправляет метрики в iocontrol.ru по HTTPS.

## Журнал захватов

| Timestamp | Brightness | Contrast | Image URL |
| :--- | :--- | :--- | :--- |
| 2026-12-08 01:42:42 | 120.5 | 200 | [Link](https://github.com/Fevlvi/ESP32-CAM_iocontrol/releases/download/py-test-1796676162/test_image.jpg) |
| 2026-12-08 01:43:47 | 120.5 | 200 | [Link](https://github.com/Fevlvi/ESP32-CAM_iocontrol/releases/download/py-test-1796676227/test_image.jpg) |
| 2026-12-08 01:44:01 | 120.5 | 200 | [Link](https://github.com/Fevlvi/ESP32-CAM_iocontrol/releases/download/py-test-1796676241/test_image.jpg) |
| 2026-12-08 01:44:35 | 120.5 | 200 | [Link](https://github.com/Fevlvi/ESP32-CAM_iocontrol/releases/download/py-test-1796676275/test_image3.jpg) |
| 2026-12-08 01:44:56 | 120.5 | 200 | [Link](https://github.com/Fevlvi/ESP32-CAM_iocontrol/releases/download/py-test-1796676296/test_image4.jpg) |