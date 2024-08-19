## Beispiel einer Minimalinstallation
<img align="right" width="200" height="200" src="images/examples/simple/wemos.jpg">
Als Beispiel einer Minimalinstalltion nehmen wir einen ESP8266 Wemos Mini D1 sowie das Wemos Relay Shield. Beides zusammengesteckt zeigt nebenstehendes Bild.
Der ESP8266 wird per MicroUSB Buchse mit einem USB Ladegerät versogt mit mindestens 1A Leistung.
Das Relay Shield wird mit dem 24VAC externem SteckerNetzteil versorgt. Dabei geht ein Pol des Netzteils an den mittleren "C" Anschluss des Relais, der andere Pol an ein Kabel des Ventils. Welches der beiden Kabel ist egal da es sich ja um eine Wechselspannung handelt. Das zweite Kabel des Ventils wird an den "NC" Ausgang des Relais angelegt.
Zum Schluss wird noch der Sketch auf den ESP8266 aufgespielt.

### Konfiguration
Zuerst muss der ESP ins lokale WiFi eingebunden werden. Siehe dazu [Start und Einbindung ins lokale WiFi](Start-und-Einbindung-ins-lokale-WiFi). Sobald diese im Wifi eingebunden ist, kann das Webfrontend des ESP über die IPAdresse aufgerufen werden, zb.:
>http://192.169.1.12

Die folgenden Abbildungen zeigt eine beispielhafte Konfiguration. Hierzu wird von folgenden Gegebenheiten ausgegangen:
* Wir nennen den ESP "**PumpControl**"
* Das RelayShield ist über D5 des ESP angebunden
* Wir nennen das Ventil "**Ventil1**"
* Wir bauen **keine **Abhängigkeiten zu anderen Ventilen ein, deshalb deaktivieren wir die Relation 1 (Relation 1 kann/darf nie gelöscht werden)
* wir haben kein OLED
* wir haben kein Trinkwasser Bypass
* wir haben keinen Sensor

### Startseite mit Statusübersicht
[[images/examples/simple/page_status.jpg]]
### Basiseinstellungen
[[images/examples/simple/page_basics.jpg]]
### Einstellungen für den optionalen Sensor
[[images/examples/simple/page_sensor.jpg]]
### Einstellungen der Ventile
[[images/examples/simple/page_valve.jpg]]
### Einstellungen zu optionalen Relationen
[[images/examples/simple/page_relations.jpg]]

### erster Test
Wenn alles korrekt eingerichtet ist, öffnen wir das Ventil für 10 Sekunden per MQTT Message (siehe Links: MQTT Desktop Client)

    PumpControl/Ventil1/on-for-timer 10

Falls man vorher auf das Topic "PumpControl/#" im MQTT subscribed hat, müsste man nun folgende Statusmessages im MQTT sehen

    PumpControl/Ventil1/state 1
    PumpControl/Ventil1/Threads 1

nach Ablauf der 10 Sekunden sollte das Ventil wieder selbständig schließen und folgende Messges im MQTT zu sehen sein:

    PumpControl/Ventil1/state 0
    PumpControl/Ventil1/Threads 0

### Links: 
- [x] [ESP8266 ESP-12 D1 Mini-Modul NodeMcu Lua WIFI Development Board Micro](https://www.amazon.de/Mini-Modul-Development-Basierend-ESP-8266EX-Digital-Pin/dp/B07JD5TDVC/)
- [x] [1-Kanal Relais Shield für Arduino D1 Mini WiFi](https://www.amazon.de/DollaTek-1-Kanal-Relais-Arduino-Entwicklungsboard/dp/B07DK1FZF9/)
- [x] [AC - AC 24V Steckernetzteil 5,5mm Hohlstecker Wechselspannung Netzteil Trafo (Ampere: 1A) (24V/500mA)](https://www.amazon.de/AC-Steckernetzteil-Hohlstecker-Wechselspannung-Netzteil/dp/B07GT4WY1N/)
- [x] [Hunter Magnetventil PGV-101-mmB](https://www.amazon.de/Hunter-PGV-101-Magnetventil-PGV-101-mmB/dp/B001P0ESSE/)
- [x] [MQTT Desktop Client](https://mqttfx.jensd.de)