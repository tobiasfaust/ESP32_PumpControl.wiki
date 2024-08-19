Es können mehrere "[1-Wire 8-Channel Addressable Switch](https://www.maximintegrated.com/en/products/ibutton-one-wire/memory-products/DS2408.html)" DS2408 am ESP angeschlossen werden. Der ESP übernimmt die Funktion des Busmasters im 1Wire Bus und steuert die DS2408 Clients an.

### Anschluss am ESP
<img align="right" width="200" height="200" src="images/DS2408_module_Single.jpg">
Im einfachsten Fall wird der DS2408 mit 3.3V betrieben welches den Einsatz eines Levelshifters überflüssig macht. Welchen Port man am ESP als 1Wire Port definiert ist jedem selbst überlassen.

<br>
<br>

|DS2408|ESP|
|:---:|:---:|
|VCC  | 3.3V|
|GND  |GND  |
|OWD0 |Onewire Port am ESP|

### weitere Beispiele für 1wire DS2408 Hardware

<table><tr>
<td><a href="images/DS2408_module_Hutschiene.jpg "><img src="images/DS2408_module_Hutschiene.jpg " width="300" target="_blank"></a></td>
<td><a href="images/DS2408_module.jpg "><img src="images/DS2408_module.jpg" width="300" target="_blank"></a></td>
</tr></table>

***

### Teileliste
1.    [x] [1-wire Portexpander; DS2408; 3,3/5VDC ](https://www.tme.eu/de/details/mikroe-1874/erweiterungsboards/mikroelektronika/expand-3-click/)
1.    [ ] [1-Wire 8-Fach Schaltmodul 230V 16A mit Tastereingängen V2](https://www.esera.de/produkte/schnaeppchen/431/1-wire-8-fach-schaltmodul-230v-16a-mit-tastereingaengen-v2?c=119)