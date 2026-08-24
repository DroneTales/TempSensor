# Датчик температуры и влажности для Apple Home

Здесь вы найдете прошивку и схему для датчика температуры и влажности с OLED дисплеем, совместимого с Apple Home. Если у вас возникли какие либо вопросы смело задавайте из в моем [телеграм канале](t.me/drone_tales),  
 
**Используемые компоненты**

- Датчик температуры и влажности DHT11 - 1 шт.
- OLED SSD1306 128x64 i2c - 1 шт.
- ESP32C3FN4 Super Mini - 1 шт.
- Резистор 10K - 1 шт.
- Кнопка - 1 шт.
- Блок питания 5V 1A - 1 шт.
 
**Используемые библиотеки Arduino**

- esp32 by Espressif Systems (board) 3.3.7
- HomeSpan 2.1.7
- Adafruit GFX Library 1.12.4
- Adafruit SSD1306 2.5.16
 
**Настройки Arduino IDE**

- Board: ESP32C3 Dev BModule
- ESP CDC On Boot: Enabled
- CPU Frequency: 160MHz (WiFi)
- Core Debug Level: None
- Erase All Flash Before Sketch Upload: Disabled
- Flash frequency: 80Mhz
- Flash Mode: QIO
- Flash Size: 4MB (32Mb)
- JTAG Adapter: Disabled
- Partition Scheme: Huge APP (3MB No OTA/1MB SPIFFS)
- Upload Speed: 921600
- Zigbee Mode: Disabled
- Programmer: Esptool
