Auf dieser Seite werden alle verfügbaren Ventile erstellt sowie aktiviert/deaktiviert, mit einem MQTT Substring versehen auf welches jedes Ventil individuell regaieren soll sowie die dazugehörige Ventil-Portadresse eingestellt.

[[images/examples/simple/page_valve.jpg]]

Folgende Daten müssen pro Ventildefinition eingetragen werden:

| LfdNr | Name   | Beispiel        | LangBeschreibung |
| :---: | :---:  | :---            | :---            |
| 1     | Aktiv  | Ja/Nein         | Aktivierung bzw Deaktivierung des Ventils|
| 2     | MQTT Substring| Ventil1  | Angabe des MQTT Substrings|
| 3     | Type   | normal|bistabil | Angabe ob es sich um ein normales oder Bistabiles Ventil handelt|
| 4     | Port   | 1..256          | Portnummer, siehe [Definition/Verschlüsselung der Portnummern](Definition-Verschlüsselung-der-Portnummern)|
| 5     | Reverse| Ja/Nein         | Aktiviere, wenn das Ventil auf LOW schaltet, keine Funktion für TB6612FNG Controller|
| 6     |Auto Off| 0..65000        | Angabe in Sekunden, wann das Ventil spätestens ausgeschaltet werden soll, falls es nicht mit einem on-for-timer eingeschaltet wurde. 0 = deaktiviert| 

Wird als Typ ein bistabiles Ventil ausgewählt, so werden anstatt des normalen "Ports" die folgenden Werte abgefragt:

| LfdNr | Name   | Beispiel        | LangBeschreibung |
| :---: | :---:  | :---            | :---:            |
| 4     | Port1  | 1..256         | Portnummer für Kanal 1|
| 5     | ms     | 250            | Angabe der Millisekunden, die Dauer des Stromstosses auf Port1 |
| 6     | Port2  | 1..256         | Portnummer für Kanal 2|
| 7     | ms     | 30             | Angabe der Millisekunden, die Dauer des Stromstosses auf Port2 |
