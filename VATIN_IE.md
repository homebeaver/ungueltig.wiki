<!--- ### VATIN_IE --->

### IRLAND value added tax identification number
Ab 01.01.2013 new Style 8 or 9 characters. Beim neunstelligen Format ist die Prüfziffer an vorletzter Stelle.

#### Abkürzungen

- VAT No
- CBL

#### Freigabe 
- Konstruktionsregeln : JA
- Name und Adresse : JA

#### Beispiele
- IE `9700053D` : gültig APPLE DISTRIBUTION INTERNATIONAL LTD, HOLLYHILL INDUSTRIAL ESTATE, CORK
- IE `6388047V` : gültig GOOGLE IRELAND LIMITED
- IE `8473625E` : achtstellig, ungültig aus pruefziffernberechnung.de
- IE `3628739L` : achtstellig, ungültig aus BMF_UID_Konstruktionsregeln.pdf bmf.gv.at
- IE `3628739UA` : neunstellig, ungültig aus BMF_UID_Konstruktionsregeln.pdf bmf.gv.at
- IE `6433435F` : gültig EOBO LIMITED, SHANNON aus https://old.formvalidation.io/validators/vat/
- IE `6433435OA` : valide, aber ungültig, aus https://old.formvalidation.io/validators/vat/
- IE `9950958B` : gültig HAUPPAUGE DIGITAL EUROPE SARL, DUBLIN aus [adresslabor.de](https://www.adresslabor.de/en/products/vat-id-no-check.html) und
- IE `2251597K`, `8Y93637V` (old Style), `6693587J` alle ungültig

#### Länge und Formate
- (alt) acht, die zweite Stelle kann und die letzte Stelle muss ein Buchstabe sein 
oder 
- neun Stellen (ab 01.01.2013) , 1. - 7. Stelle Ziffern , 8. Stelle Buchstaben von A bis W , optionale 9. Stelle Buchstaben von A bis I
- $${\color{grey}1234567 \color{blue}P}$$
- $${\color{grey}1234567 \color{blue}P \color{red}A}$$

#### Prüfzeichensystem
Das verwendete MOD 23 Verfahren ist **kein** [ISO 7064 Sicherheitsverfahren](https://de.wikipedia.org/wiki/ISO/IEC_7064).

#### Quellen
- [BMF_UID_Konstruktionsregeln.pdf bmf.gv.at](https://www.bmf.gv.at/dam/jcr:9f9f8d5f-5496-4886-aa4f-81a4e39ba83e/BMF_UID_Konstruktionsregeln.pdf) enthält Infos für drei Formate: Version 1 (old Style), Version 2 (new Style 8 characters), Version 3 (new Style 9 characters)
- Das Beispiel auf [pruefziffernberechnung.de](http://www.pruefziffernberechnung.de/U/USt-IdNr.shtml#PZBE) basiert auf dem achtstelligen Format

