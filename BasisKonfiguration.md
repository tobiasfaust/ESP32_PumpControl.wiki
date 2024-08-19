Auf dieser Seite werden alle Grundeinstellungen getätigt. Diese sind für eine Minimalinstalltion zwingend notwendig.

[[images/examples/simple/page_basics.jpg]]

| LfdNr | Einstellung | Bsp. Value | Beschreibung                               |
| :---: | :---:       | :---:      | :---                                       |
| 1     | Gerätename  | PumpControl| Eindeutiger Name dieses Devices. Dieses ist auch gleichzeitig das erste Identitätsmerkmal im MQTT |
| 2     | MQTT Host   | 192.178.1.10 | IP-Adresse des MQTT Servers |
| 3     | MQTT Port   | 1883       | Port Nummer des MQTT Servers |
| 4     | Pin SDA     | 0          | GPIO des Pin, der für I2C SDA genutzt wird |
| 5     | Pin SCL     | 4          | GPIO des Pin, der für I2C SCL genutzt wird |
| 6     | Max. parallel| 0..16     | Anzahl der maximalen parallel geöffneten Ventile. Die Einstellung hängt von der maximalen Durchflussmenge ab um einen minimalen Betriebsdruck an den Bewässerungsaktoren zu gewährleisten. Auswahl 0 bedeutet = deaktiviert|
| 7     | OneWire aktiv| Ja/Nein   | Aktivieren wenn OneWire genutzt werden soll|
| 8     | OneWire Pin | D1...D16   | Pin am ESP der für den OneWire Bus genutzt werden soll|
| 9     | Aktivierung eines OLED | Ja/Nein | Das OLED ist Optional, siehe auch [Anschluss eines SSD1306 OLED Displays](Anschluss-eines-SSD1306-OLED-Displays)|
| 10    | Adresse OLED1306 | 3C | i2c Adresse des OLED 1306 in hex (ohne 0x), 3C = 0x3C|
| 11    | Aktivierung eines Trinkwsser Bypass| Ja/Nein | |
| 12    | Trinkwasser Bypass| [Ventil] | Auswahl eines bereits konfigurierten Ventils welches als TrinkwasserBypass fungiert|
| 13    | Automatisches Update | Auto/Manuell | siehe [[Update-Automatisierung]] |
| 14    | Update-URL | URL | URL des json Files für Updates |
| 15    | Auswahl der Stage | Prod/PreLive/Dev | Produktive Stable Releases oder ReLive oder Beta Phasen Development Releases |

### Anmerkungen zum Trinkwasser Bypass 
Es gibt die Möglichkeit einen Trinkwasserbypass zu konfigurieren falls der Regenspeicher leer ist bzw die eingestellte Füllstandsuntergrenze erreicht hat um dann auf Trinkwasser oder eine andere alternative Quelle umzustellen.
Dazu wird an diesem Port natürlich kein klassisches Magnetventil sondern in 3Wegeventil angeschlossen. Damit der Umschaltprozess funktioniert muss ein Sensor konfiguriert sein der die Füllhöhe des Regenspeichers kontinuierlich misst. 
In dem Beispiel der [Ringleitung](Beispiel-Ringleitung) ist in der Illustration ein solches 3Wegeventil enthalten
