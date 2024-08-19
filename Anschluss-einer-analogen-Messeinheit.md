Die Inspiration zur Verwendung dieses Sensors kam aus dem [FHEM-Forum](https://forum.fhem.de/index.php/topic,93308.0.html) (Dank an Billy) sowie die [dort referenzierte Vorarbeit](http://www.davidhunt.ie/4-20ma-level-sensor-for-kerosene-tank/).

Zur Messung des Füllstandes der Zisterne/Regenwassertonne kann folgender Sensor verwendet werden. 

<img align="right" height="300" src="images/levelsensor.jpg">

Dieser Sensor wird im Tank bis zum Boden versenkt und misst die Füllhöhe anhand des Differenzdrucks. Deshalb ist es wichtig, das das im Kabel des Levelsensors befindliche Luftröhrchen zum Druckausgleich nicht verstopft wird und dementsprechend sorgsam offen bleiben muss.

Die Spezifikationen sehen gut aus, es gibt Versionen von 0-1m bis zu 0-10m Wasserstand. Hier ein Beispiel für einen 0-5m Sensor:

* Range: **0-5m** H2O/50kPa;
* Cable Length: 6 meters
* Measurement Medium: Water, Diesel, Fuel and Acid;
* Power Supply: **12-32VDC**;
* Output Signal: **4-20mA**;
* Accuracy: ±0.5%FS;
* Overload Capacity: Two times full-scale pressure;
* Operating Temperature: -20—120;
* Waterproof Class: IP68;
* Load Resistance: less than(U-10)/0.02Ω;
* Shell Material: 316L stainless steel;
* Explosion-proof Type: Exia II CT6;

Dieser Sensor gibt ein analoges Signal über 4-20mA. Es wird ein Konverter benötigt um das Signal in ein 0-3.3V Signal zu wandeln. Dazu kann am besten ein einstellbarer Konverter verwendet werden. Diesen muss man mittels Jumper auf das 3.3V Ausgangssignal einstellen - beide Jumper 1/2 und 3/4 müssen entfernt werden. (siehe Teileliste)

**Wichtig**: **Vor** Anschluss des Analogsignals an den ESP muss mit einem Multimeter überprüft werden, das der Konverter im maximalen Fall (Füllhöhe 100%) nicht mehr als 3.3V bereitstellt. Andernsfalls kann der ESP oder ADS1115 zerstört werden.

Der Sensor benötigt 12-36VDC, empfohlen sind 24VDC. Da für den ESP8266 bereits 5VDC verfügbar sind kann ein BoostKonverter zur Stromversorgung verwendet werden (siehe Teileliste).

**Wichtig**: Der Levelsensor benötigt ca 300mA. Die Stromquelle muss entsprechend dimensioniert werden. Ein Anschluss an den 5V Pin des ESP ist nicht zu empfehlen. Das externe Netzteil mit mindestens 1A sollte sowohl am ESP als auch am Levelsensor angeschlossen werden.

Alles zusammen in einem Schaltplan sowie fertig verdrahtet sieht es folgendermassen aus:

<table><tr>
<td><a href="images/circuit_Levelsensor.JPG"><img src="images/circuit_Levelsensor.JPG" width="300" target="_blank"></a></td>
<td><a href="images/LevelSensorElektronik1.jpg"><img src="images/LevelSensorElektronik1.jpg" width="300" target="_blank"></a></td>
<td><a href="images/LevelSensorElektronik2.jpg"><img src="images/LevelSensorElektronik2.jpg" width="300" target="_blank"></a></td>
</tr></table>

### Anschluss über einen ADS1115 Analog-Digital Converter (ADC)
Bei vielen ESP32 ist der onboard ADC sehr ungenau. Z.b. schwankt der gemessene Wert bei einem stabilen Analogsignal über +/- 10%. Da bei dieser Volatilität eine stabile Füllhöhenmessung nicht möglich ist wird die Nutzung eines externen präzisen AnalogDigitalConverter empfohlen. Der ADS1115 ADC ist am i2c Bus anzuschließen. Wenn dieser am i2c-Bus erkannt wird, wird die i2c Adresse auf der Statusseite ausgewiesen. Diese Adresse kann dann auf der Konfigurationsseite ([[Konfiguration-eines-Sensors]]) des Sensors eingetragen werden.

<table><tr>
<td><a href="images/ads1115.jpg"><img src="images/ads1115.jpg" width="300" target="_blank"></a></td>
<td><a href="images/circuit_ads1115_1.jpg"><img src="images/circuit_ads1115_1.jpg" width="300" target="_blank"></a></td>
<td><a href="images/circuit_ads1115_2.jpg"><img src="images/circuit_ads1115_2.jpg" width="300" target="_blank"></a></td>
</tr></table>

***

### Teileliste
1.    [x] [Level Transmitter Sensor 4-20mA](https://de.aliexpress.com/item/32861308733.html)
1.    [x] [BoostConverter StepUp Adjustable Module](https://www.aliexpress.com/item/MT3608-DC-DC-Inverter-Boost-Converter-Voltage-Step-Up-Adjustable-Power-Step-up-Supply-Module-2A/32833505298.html)
1.    [x] [Current to Voltage 4-20mA to 0-2.5V/3.3V/5V/10V Converter](https://www.ebay.de/itm/0-4-20mA-To-0-3-3V-5V-10V-Current-To-Voltage-Module-Transmitter-Signal-Converter/173575707259)
1.    [ ] Optional: [ADS1115 I2C Analog-Digital-ADC-Modul 16-Bit 4-Kanal-ADC-Entwicklungsboard Analog-Digital-Wandlermodul](https://www.amazon.de/dp/B07QQTGC3W/ref=cm_sw_em_r_mt_dp_Q92BB4EMRR8HG2MFBQFS?_encoding=UTF8&psc=1)