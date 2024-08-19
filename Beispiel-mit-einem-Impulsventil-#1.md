## Beispiel eines Minimalinstallation mit Impulsventil
<img align="right" width="300" height="300" src="images/Mini_Impulsventil.jpg">
Als Beispiel einer Minimalinstalltion nehmen wir einen ESP8266 Node MCU mit passendem ESP8266 Motor Shield. Beides zusammengesteckt zeigt nebenstehendes Bild. Siehe dazu auch [[Anschluss-von-bistabilen-Ventilen]].
Das Motor Shield Board wird per Schraubklemmen mit einem Ladegerät Eurer Wahl gemäß den Boardspezifikationen versogt mit mindestens 1A Leistung. Je nach verwendeten Impulsventilen ist ein weiteres Netzteil notwendig.
<br><br>
In diesem Beispiel wird ein 3.6VDC Impulsventil sowie ein 5V Netzteil verwendet sodass einfache Drahtbrücken zu den Schraubklemmen der Motorversorgung ausreichen. Solch 1-Netzteil Konfuguration funktioniert mit Impulsventilen bis 9VDC da das hier genutzte MotorShield bis 9VDC betrieben werden kann.
<br><br>
Zum Schluss wird noch der Sketch auf den ESP8266 aufgespielt.

### Konfiguration
Zuerst muss der ESP ins lokale WiFi eingebunden werden. Siehe dazu [Start und Einbindung ins lokale WiFi](Start-und-Einbindung-ins-lokale-WiFi). Sobald diese im Wifi eingebunden ist, kann das Webfrontend des ESP über die IPAdresse aufgerufen werden, zb.:
>http://192.169.1.12

Die folgenden Abbildungen zeigt eine beispielhafte Konfiguration. Hierzu wird von folgenden Gegebenheiten ausgegangen:
* Wir nennen den ESP "**PumpControl**"
* Das Ventil ist am A-Port des Motorshields angebunden
* Wir nennen das Ventil "**Ventil1**"
* Wir bauen **keine **Abhängigkeiten zu anderen Ventilen ein, deshalb deaktivieren wir alle Relationen (Relation 1 kann/darf nie gelöscht werden)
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
[[images/examples/simpleImpuls/page_valve.JPG]]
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

### Finaler Aufbau mit Gehäuse
Mit einer IP54 100mm Abzweigdose können alle Komponenten spritzwassergeschützt untergebracht werden. Mit jeweils einer Schlauchtülle kann das Ventil an zb. den 1/2" Gardena Verlegeschlauch angeschlossen werden.

<table border="0"><tr>
<td><img height="300" src="images/examples/simpleImpuls/BasisImpulsFinal1.jpeg"></td>
<td><img height="300" src="images/examples/simpleImpuls/BasisImpulsFinal2.jpeg"></td>
<td><img height="300" src="images/examples/simpleImpuls/BasisImpulsFinal3.jpeg"></td>
</tr></table>

### Links: 
- [x] [NodeMCU + Motor Shield Development Kit WiFi ESP-12E ESP8266 ESP 12E for Arduino](https://www.amazon.de/dp/B07LH4JTFM)
- [x] [Goobay 3-12V Universal-Netzteil mit max. 12W / 1000mA](https://www.amazon.de/dp/B00ESDII6S)
- [x] [Elektrisches Magnetventil, 3,6 VDC 1/2"Elektromagnetisches Impulsventil Messingmagnetventil Für die Wasserregelung ](https://www.amazon.de/dp/B07ZHDF5QM)
- [x] [MQTT Desktop Client](https://mqttfx.jensd.de)
- [x] [PP-Schlauchtülle Überwurfmutter x Tülle 1/2" x 13mm; ArtNr:PF251](https://www.pvc-welt.de/PP-Schlauchtuelle-Ueberwurfmutter-x-Tuelle_3)
- [x] [Kopp 348804003 Abzweigdose Aufputz-Feuchtraum, ohne Klemmleiste, IP 54, 100 x 100 x 40mm](https://www.amazon.de/dp/B0029ZIXTY)