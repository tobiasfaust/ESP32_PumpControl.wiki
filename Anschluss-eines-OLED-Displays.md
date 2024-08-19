<img align="right" width="392" height="200" src="images/oled-example.jpg">
Zur direkten Anzeige des Zisternen Füllstandes am ESP8266 kann optional ein OLED angeschlossen werden. Darüber werden dann zusätzlich auch WiFi Daten (Signalstärke, IPAdresse, WLAN-SSID) und die MQTT Konnektivität angezeigt. 
Es gibt bereits ESP8266 NodeMCUs mit fertigen onBoard OLEDs wie hier im Screenshot zu sehen.

Folgende Oled Controller werden unterstützt:
* SSD1306 (typischerweise OLED mit 0.96")
* SH1106 (typischerweise OLED mit 1,3")

Grundsätzlich können die Pins für SDA/SCL am ESP selbst gewählt werden, müssen aber dementsprechend in der WebKonfiguration passend dazu gesetzt werden.


[[images/finalCircuit_SSD1306OLED.png]]