<!--- ### TIN_LV --->

Dänemark ( personnummer oder CPR-nummer ) - In the 1980s, the electronic system was exported to Kuwait, Jamaica, Malaysia, Thailand, Romania, Cyprus, Estonia, Latvia, Slovakia, and Saint Petersburg.

Island ( kennitala ), Estland ( isikukood ), den Niederlanden ( burgerservicenummer ) , Belgien ( rijksregisternummer ), Frankreich ( code INSEE ), Litauen ( asmens kodas ) Chile ( Rol Único Nacional oder RUN ).


### LETTLAND personas kods
siehe [Wikipedia (en)](https://en.wikipedia.org/wiki/National_identification_number#Latvia) und [Personas kods (lv)](https://lv.wikipedia.org/wiki/Personas_kods_(Latvija))

Die von Lettland vergebenen persönlichen Identifikationscodes (PIC) sind auf amtlichen Identitätsnachweisen angeführt. Die PIC dient als TIN. Sie findet in jedem amtlichen Dokument und bei jedem offiziellen Vorgang Anwendung. Die Zuweisung erfolgt durch das Amt für Staatsbürgerschafts- und Einwanderungsangelegenheiten des Innenministeriums im Zuge der Aufnahme und Aktualisierung von Daten über natürliche Personen im Bevölkerungsregister. Der 
persönliche Identifikationscode bleibt unverändert, es sei denn, dass ein Geburtsdatum präzisiert oder eine Person adoptiert wird. 

Der einzige Unterschied zwischen der PIC und der TIN ist der Bindestrich zwischen der 6. und der 7. Stelle: In der TIN entfällt der Bindestrich. Infolge der Änderungen der nationalen Rechtsvorschriften werden ab dem 1. Juli 2017 persönliche Identifikationscodes ohne Angabe des Geburtsdatums vergeben. Ab dem 1. Juli 2017 ausgegebene persönliche bestehen weiterhin aus 11 Ziffern; jeder persönliche Identifikationscode wird nur einmal vergeben. Bis zum 30. Juni 2017 werden wie bisher persönliche Identifikationscodes vergeben, deren erste sechs Ziffern aus dem Geburtsdatum bestehen. Die Struktur der vor dem 1. Juli 2017 ausgegebenen persönlichen Identifikationscodes wird sich nicht ändern. 
<!-- 
In Latvia the Personal Code (Latvian: personas kods) consists of 11 digits in form DDMMYY-XNNNZ where the first six digits are person's date of birth, the next one stands for a century person was born in (0 for 19. (1800–1899), 1 for 20. (1900–1999) and 2 for 21. (2000–2099)), NNN is birth serial number in that day, and Z is checksum digit calculated in a way that modulo validation formula is equals to Z.[58]
-->
Given the input in the following format ABCDEF-XGHIZ, Validation formula is Z must equal to (1101-(1*A+6*B+3*C+7*D+9*E+10*F+5*X+8*G+4*H+2*I)) | Mod 11 | Mod 10. 

#### Abkürzungen
- NMIN : nodokļu maksātāja identifikācijas numurs

#### Aufbau
- `DDMMYYCNNGP` : 11 Ziffern, PIC Schreibwiese: `DDMMYY-CNNGP`
- `DDMMYY` : Geburtsdatum, ab 1.7.2017 `32XXXX`
- `C` : Jahrhundert kodiert 0..7
- `NNG` : Seriennummer, die nach Geschlecht und Geburtsreihenfolge der Person vergeben wird 
- `P` : Prüfziffer 

#### Beispiele
Die CNP ist auf den diversen amtlichen Identitätsnachweisen angeführt: 
- Reisepass
- Personalausweis
 
![ID-Card](https://upload.wikimedia.org/wikipedia/commons/5/54/Latvia-ID_%28Front%29.png)

- `32503511782` : siehe oben (ohne Geburtsdatum)
- `29075810403` : teppo
- `11111111410`
- `12128288882`
- `16117122345`

#### Prüfzeichensystem
Es wird eine Variante des [[MOD 11-2]] Verfahrens verwendet.

Das verwendete MOD-11-2 Verfahren ist ein [ISO 7064 Sicherheitsverfahren](https://de.wikipedia.org/wiki/ISO/IEC_7064).

#### Quellen
- https://taxation-customs.ec.europa.eu/online-services/online-services-and-databases-taxation/tin-taxpayer-identification-number_de
- [Online-Prüfmodul für TINs](https://ec.europa.eu/taxation_customs/tin/#/check-tin)

