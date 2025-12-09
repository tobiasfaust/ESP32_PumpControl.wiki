Nachdem nun der ESP fröhlich seine Daten ins MQTT schiebt muss nun die Steuerung in FHEM aufgebaut werden.

## Basiskonfiguration
Es wird davon ausgegangen das in FHEM bereits ein MQTT Server Device definiert ist.
* Mosquitto Server via **MQTT** Modul
* oder ein FHEM eigener MQTT Broker via **MQTT_SERVER** Modul

Gehen wir davon aus das der ESP über die Weboberfläche analog des [Minimalbeispiels](Beispiel-Minimal-Installation) wie folgt konfiguriert wurde:
* Hostname: PumpControl
* 1 Ventil mit dem SubTopic: Tomaten

## Automatisierung
Zum Zwecke der Automatisierung haben wir ebenfalls einen Bodenfeuchtesensor (BF_Tomaten) in FHEM definiert, der einen prozentualen Wert im Reading moisture liefert. Dies kann zb. ein im ESP-Pumpcontrol konfigurierter Bluetooth Xiaomi Plant Sensor oder standard Analog Bodenfeuchtesensor sein der seine Werte ebenfalls via MQTT ans FHEm sendet.  
Weiterhin ist zur Wetterabhängigen Bewässerung ein PROPLANTA Device (Agroweather) definiert.
Die einzelnen Schwellwerte werden über UserReadings eingestellt. Das ermöglicht später auch eine TabletUI Integration.

Das DOIF arbeitet wie folgt:
Sobald der eingestellte Bodenfeuchtewert unterschritten wird (hier: 29%) und der prognostizierte Niederschlag des aktuellen Tages ebenfalls unter dem eingestellten Schwellwert (hier: 3mm) liegt, wird das Bewässerungsventil für 300 sekunden geöffnet.<br>
**Oder** der Bodenfeuchtewert liegt noch weiter darunter (hier: 25%), dann wird unabhängig des erwarteten Niederschlags das Ventil für 300sek geöffnet. Das ist zb. dann relevant wenn NIederschlag erwartet wird, aber es trotzdem nicht regnet ;)<br>
**Oder** der erste Zeitpunkt ist eingestellt und ein Soll Bodenfeuchtewert, dann wird nur einmal exakt zu diesem Zeitpunkt bewässert wenn der Sollwert über dem IST Wert liegt. Der eingestellte Niderschlagsschwellwert wird aber berücksichtigt.<br>
**Oder** der erste Zeitpunkt ist ausgewählt und kein Soll Bodenfeuchtewert (= 0) dann wird zum Zeitpunkt bewässert. Der eingestellte Niderschlagsschwellwert wird aber berücksichtigt.<br>
**Oder** der erste und zweite Zeitpunkt ist eingestellt, ein Soll Bodenfeuchtewert und Niederschlagsschwellwert muss ebenfalls eingestellt sein. dann wird bis zum Erreichen der Soll Bodenfeuchte bewässert aber nur innnerhalb des eingestellten Zeitfensters.

Hier ist die komplette FHEM Definition:
[fhem.cfg](https://github.com/tobiasfaust/ESP32_PumpControl/blob/development/FHEM/fhem.cfg)


## Visualisierung im TabletUI
<a href="images/examples/FHEMIntegration/ftui3_index.jpeg" target="_blank" rel="noopener noreferrer">
  <img align="right" width="400" height="300" src="images/examples/FHEMIntegration/ftui3_index.jpeg" alt="FTUI Visualization">
</a>

Hier ein Beispiel wie eine Visualisierung aussehen könnte. Das Sprinkle Symbol zeigt, ob das Ventil geöffnet/geschlossen ist. Mit einem Druck auf das Symbol wird ein Schaltvorgang (on-for-timer) sofort ausgelöst. Ein weiterer Druck schließt das Ventil vorzeit vor Ablauf des on-for-timers.
<br><br>
Die Anzeigen der Bodenfeuchte, des Nährstoffgehaltes und der Batteriezustand beziehen sich auf den eingesetzten Bodenfeuchtesensor, hier ein Bluetooth Xiaomi Plant Sensor. Daneben die Online/Offline Statusanzeigen des Pumpcontrol- und Bodenfeuchte devices.
<br><br>
Mit dem Settings Symbol ganz rechts öffnet sich das Settings Menü mit dem man die im Device definierten Userreadings einstellen kann.
<br><br>

<a href="images/examples/FHEMIntegration/ftui3_settings_popup.png" target="_blank" rel="noopener noreferrer">
  <img align="right" width="400" height="300" src="images/examples/FHEMIntegration/ftui3_settings_popup.png" alt="FTUI Settings Popup">
</a>

Der Schalter für die Automatik aktiviert/deaktivert das DOIF.
<br><br>

Als Erstes muss das Template **[template_sprinkle.html](https://github.com/tobiasfaust/ESP32_PumpControl/blob/development/FHEM/template_sprinkle.html)** definiert werden. Dieses kann unverändert aus github 1:1 übernommen werden. Anschließend kann das Template im eigentlichen TabletUI Code eingebettet und mit Parametern gefüllt verwendet werden. Weiterhin muss das **[soil_moisture.svg](https://github.com/tobiasfaust/ESP32_PumpControl/blob/development/FHEM/soil_moisture.svg)** ebenfalls in den FTU3-Order kopiert werden.

Die folgende index.html Seite zeigt ein Beispiel. Die Parameter müssen ggf nach den vorherrschenden Namensgebungen angepasst werden. **[index.html](https://github.com/tobiasfaust/ESP32_PumpControl/blob/development/FHEM/index.html)**


### Links: 
- [x] Das FTUI Template: [template_sprinkle.html](https://github.com/tobiasfaust/ESP32_PumpControl/blob/development/FHEM/template_sprinkle.html)
- [x] Die FTUI Vorlage: [index.html](https://github.com/tobiasfaust/ESP32_PumpControl/blob/master/FHEM/ftui_garden_sprinkle.html)
- [x] Die fhem.cfg der fhem Hauptinstalltion: [fhem.cfg](https://github.com/tobiasfaust/ESP32_PumpControl/blob/development/FHEM/fhem.cfg)

