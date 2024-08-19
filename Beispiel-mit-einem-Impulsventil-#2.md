## Beispiel eines Minimalinstallation mit doppeltem Impulsventil und TB6612 MotorShield
<img align="right" width="300" height="300" src="images/Mini_Impulsventil.jpg">
Im zweiten Beispiel mit Impulsventilen bauen wir eine Ventilbox mit 2 Ventilen an einem Wemos TB6612FNG I2C MotorShield.  
Dazu werden folgende Bauteile benötigt (Links dazu am Ende des Aktikels)
* ESP6266 Wemos Mini D1
* Wemos TB6612FNG I2C MotorShield
* optional: Wemos Mini D1 Power Shield
* optional: Wemos Dual Base für Mini D1 
* 2 Mini Bistabile Ventile 3.6VDC

Das PowerShield benötigt man wenn mehr als 5VDC anliegen. Andernfalls kann das PowerShield auch weggelasen werden.
Das Dual Base benötigt man, wenn man nur eine begrenzte Bauhöhe des Gehäuses zur Verfügung hat (wie hier im Beispiel)

### Vorbereitung des Wemos TB6612FNG I2C MotorShield
Das MotorShield Board muss zwingend vor der ersten Verwendung vorbereitet und mit einer aktuellen Firmware aktualisiert werden. Ohne diesen Schritt funktioniert das Board nicht. Siehe dazu auch [[Anschluss-von-bistabilen-Ventilen]].

<table border="0"><tr>
<td><img height="300" src="images/examples/impuls-tb6612/tb6612.jpg"></td>
<td><img height="300" src="images/examples/impuls-tb6612/tb6612_esp8266.jpg"></td>
</tr></table>

### Abschlussarbeiten
Nun wird per Schraubklemmen am POwerShield, oder der ESP direkt per MicroUSB Stecker mit einem Ladegerät Eurer Wahl gemäß den Boardspezifikationen versogt mit mindestens 1A Leistung. Je nach verwendeten Impulsventilen (abweichend aus diesem Artikel) ist ein weiteres Netzteil notwendig.
<br><br>
In diesem Beispiel wird ein 3.6VDC Impulsventil sowie ein 5V Netzteil verwendet sodass einfache Drahtbrücken von den 5V zu den Anschlüssen der Motorversorgung ausreichen. Solch 1-Netzteil Konfiguration funktioniert mit Impulsventilen bis 9VDC da das hier genutzte MotorShield bis 15VDC betrieben werden kann. Allerdings ist auch dann das PowerShield zwingend notwendig.
<br><br>
Zum Schluss wird noch der Sketch auf den ESP8266 aufgespielt.

### Konfiguration
Zuerst muss der ESP ins lokale WiFi eingebunden werden. Siehe dazu [Start und Einbindung ins lokale WiFi](Start-und-Einbindung-ins-lokale-WiFi). Sobald diese im Wifi eingebunden ist, kann das Webfrontend des ESP über die IPAdresse aufgerufen werden, zb.:
>http://192.169.1.12

Die folgenden Abbildungen zeigt eine beispielhafte Konfiguration. Hierzu wird von folgenden Gegebenheiten ausgegangen:
* Wir nennen den ESP "**PumpControl**"
* Die Ventile sind am A- und am B-Port des Motorshields angebunden
* Wir nennen die Ventile "**Ventil1**" und "**Ventil2**"
* Wir bauen **keine **Abhängigkeiten zu anderen Ventilen ein, deshalb deaktivieren wir alle Relationen (Relation 1 kann/darf nie gelöscht werden)
* wir haben kein OLED
* wir haben kein Trinkwasser Bypass
* wir haben keinen Sensor

**Wichtig:** Da bei diesem MotorShield pro Motor nur ein Port notwendig ist, muss der selbe Port 2x eingetragen werden, siehe Abbildung

### Startseite mit Statusübersicht
[[images/examples/impuls-tb6612/page_status.jpg]]
### Basiseinstellungen
[[images/examples/impuls-tb6612/page_basics.jpg]]
### Einstellungen für den optionalen Sensor
[[images/examples/impuls-tb6612/page_sensor.jpg]]
### Einstellungen der Ventile
[[images/examples/impuls-tb6612/page_valve.jpg]]
### Einstellungen zu optionalen Relationen
[[images/examples/impuls-tb6612/page_relations.jpg]]

### erster Test
Wenn alles korrekt eingerichtet ist, öffnen wir das Ventil A für 10 Sekunden per MQTT Message (siehe Links: MQTT Desktop Client)

    PumpControl/Ventil1/on-for-timer 10

Falls man vorher auf das Topic "PumpControl/#" im MQTT subscribed hat, müsste man nun folgende Statusmessages im MQTT sehen

    PumpControl/Ventil1/state 1
    PumpControl/Ventil1/Threads 1

nach Ablauf der 10 Sekunden sollte das Ventil wieder selbständig schließen und folgende Messges im MQTT zu sehen sein:

    PumpControl/Ventil1/state 0
    PumpControl/Ventil1/Threads 0

### Finaler Aufbau mit Gehäuse
Mit einer IP54 80x130mm Abzweigdose können alle Komponenten spritzwassergeschützt untergebracht werden. Mit jeweils einer 1/2" zu 13mm Schlauchtülle können die Ventile an zb. den 1/2" Gardena Verlegeschlauch angeschlossen werden.

<table border="0"><tr>
<td><img height="300" src="images/examples/impuls-tb6612/BasisImpulsFinal1.jpg"></td>
<td><img height="300" src="images/examples/impuls-tb6612/BasisImpulsFinal2.jpg"></td>
<td><img height="300" src="images/examples/impuls-tb6612/BasisImpulsFinal3.jpg"></td>
</tr></table>

### Links: 
- [x] [Motor Shield für WeMos D1 Mini TB6612FNG Wemos I2C Dual Motor Driver Shield Driving Module with Serial Port](https://www.amazon.de/Shield-TB6612FNG-Driver-Driving-Module/dp/B07VMGV5HW)
- [x] [Goobay 3-12V Universal-Netzteil mit max. 12W / 1000mA](https://www.amazon.de/dp/B00ESDII6S)
- [x] [Elektrisches Magnetventil, 3,6 VDC 1/2"Elektromagnetisches Impulsventil Messingmagnetventil Für die Wasserregelung ](https://www.amazon.de/dp/B07ZHDF5QM)
- [x] [MQTT Desktop Client](https://mqttfx.jensd.de)
- [x] [PP-Schlauchtülle Überwurfmutter x Tülle 1/2" x 13mm; ArtNr:PF251](https://www.pvc-welt.de/PP-Schlauchtuelle-Ueberwurfmutter-x-Tuelle_3)
- [x] [Kopp 348804003 Abzweigdose Aufputz-Feuchtraum, ohne Klemmleiste, IP 54, 80 x 130 x 40mm](https://www.amazon.de/gp/product/B004JXU95U)