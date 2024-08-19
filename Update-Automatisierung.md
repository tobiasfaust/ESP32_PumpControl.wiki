<img align="right" width="500" height="205" src="images/update_auto.png">
Mittels automatischem Update kann der ESP neue Releases abhängig der gewählten Stage [Produktion|PreLive|Development] vollautomatisch empfangen. Das spart die Zeit eines manuellen Updatens, insbesondere wenn man mehrere Devices im Einsatz hat. 
Alle 60min wird die aktuell installiert Version gegen die neueste verfügbare Version pro gewählter Stage geprüft. Wird hier eine Abweichung festgestellt, so wird die neue Version sofort installiert.
<br>
<br>
<br>
<img align="right" width="500" height="169" src="images/update_manu.png">
Wählt man die Option des manuellen Updates aus, so werden in einer Auswahlliste alle pro Stage zur Verfügung stehenden Releases angezeigt. Mit Klick auf den Button "Install" installiert man das ausgewählte Release und der ESP startet anschließend neu.
<br>
<br>
<br>
Seit Version 2.5.0 stehen die Binaries für die Architekturen ESP8266 und ESP32 bereit.
<br>
<br>
In der Basiskonfiguration wird das Verhalten des automatisierten Updates eingestellt. Als "Update-URL" muss je nach Typ des ESP immer die folgende Adresse angegeben werden:
<br>

**ESP8266: http://tfa-releases.s3-website.eu-central-1.amazonaws.com/ESP32_PumpControl/releases_ESP8266.json**
<br>
**ESP82: http://tfa-releases.s3-website.eu-central-1.amazonaws.com/ESP32_PumpControl/releases_ESP32.json**