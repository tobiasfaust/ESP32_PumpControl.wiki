Folgende Schritte sind notwendig um den Sketch zu bauen.

Voraussetzungen:
* installierte Arduino IDE >= 1.6.13
* in der IDE installiertes ESP8266 Board über den BoardManager, getestet mit Version **2.6.3** **2.7.4**
* oder in der IDE installiertes ESP32 Board über den BoardManager, getestet mit Version **1.0.4**

Folgende Libraries müssen als Zip oder über den LibraryManager installiert werden

|Name Library| URL|Board|
|:---|:---|:---|
|WiFiManager|https://github.com/tzapu/WiFiManager|ESP8266/ESP32|
|PubSubClient|https://github.com/knolleary/pubsubclient|ESP8266/ESP32|
|Arduino Json 5.x|https://arduinojson.org/v5/doc/installation/|ESP8266/ESP32|
|OLED SSD1306 Wire|https://github.com/ThingPulse/esp8266-oled-ssd1306|ESP8266/ESP32|
|Wemos Motor Driver|https://github.com/wemos/WEMOS_Motor_Shield_Arduino_Library|ESP8266/ESP32|
|PCF8574|https://github.com/xreef/PCF8574_library|ESP8266/ESP32|
|i2cDetect|https://github.com/tobiasfaust/i2cdetect|ESP8266/ESP32|
|Uptime|https://github.com/YiannisBourkelis/Uptime-Library|ESP8266/ESP32|
|1Wire DS2408|https://github.com/tobiasfaust/arduino-ds2408|ESP8266/ESP32|
|ESPHTTPUpdateServer|https://github.com/tobiasfaust/ESPHTTPUpdateServer|ESP32|
|ADS1115_WE|https://github.com/wollewald/ADS1115_WE|ESP8266/ESP32|

Im einfachsten einfach das library.zip aus dem letzten [Release](https://github.com/tobiasfaust/ESP32_PumpControl/releases) verwenden welches alle notwendigen Libraries enthält.