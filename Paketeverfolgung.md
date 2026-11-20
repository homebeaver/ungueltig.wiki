<!-- ### Paketeverfolgung-->

### Paketeverfolgung
Logistikdienstleitster versehen ihre Pakete mit Trackingnummern zur Sendungsverfolgung. Im Gegensatz zu [Einschreibebriefen (UPU Standard)](https://de.wikipedia.org/wiki/S10_%28UPU_Standard%29) gibt es keinen internationalen Standard für die Trackingnummern.

#### DHL
siehe https://franken-magazin.de/blog/00340-paket

DHL ging durch Privatisierung aus der [Deutschen Bundespost](https://de.wikipedia.org/wiki/Deutsche_Bundespost) hervor. Je nach Sparte werden verschiedene Trackingnummern verwendet
* für Briefe wird der internationale S10 UPU Standard verwendet
* Standard-Pakete in Deutschland haben eine 20-stellige Sendungsnummer, die mit 00340 beginnt. Für die Pfüfziffer wird ein `Modulus10_31CheckDigit` Verfahren genutzt
* DHL-Express Nummern sind 10-stellig mit einem `Modulus7CheckDigit` Verfahren
* eCommerce-Pakete in anderen Ländern sind ganz unterschiedlich (?)
#### Hermes
#### DPD
#### GLS
Die Trackingnummer bei GLS ist 12-stellig und nutzt ein ähnliches Verfahren wie DHL für ihe Standard-Pakete 
#### UPS