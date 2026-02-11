<!--- ### TIN_NL --->

### NIEDERLANDE burgerservicenummer 
Die von den Niederlanden vergebenen neun stelligen TINs sind auf amtlichen Identitätsnachweisen angeführt. 

The number does not contain any information about the person to whom it is assigned (i.e. no information, such as gender or date of birth). 

#### Abkürzungen
- BSN : Burgerservicenummer 
- sofinummer (acronym) : sofi stands for so-ciaal (social) fi-scaal (fiscal)

#### Aufbau
- $${Z_8 \ldots Z_4 Z_3 Z_2 Z_1 \color{blue}p}$$
 : 9 Ziffern, oft im Format `NNNN.NN.NNP`
- `P` : Prüfziffer 

Berechnung der Prüfziffer:

$${ \left( \sum_{i=1}^8 (i+1) \cdot Z_i \right) \space {mod} \space 11 = \color{blue}p }$$

<!--
Berechnung (Algorithmus): \(((N_{1}\times 9)+(N_{2}\times 8)+(N_{3}\times 7)+(N_{4}\times 6)+(N_{5}\times 5)+(N_{6}\times 4)+(N_{7}\times 3)+(N_{8}\times 2))\quad (\mod 11)=N_{9}\).

Die niederländische Burgerservicenummer (BSN) ist eine 9-stellige Zahl, deren letzte Ziffer eine Prüfziffer ist, um die Gültigkeit durch das [11-er Prüfverfahren (Modulo 11)](https://www.iri.com/blog/test-data/netherlands-social-fiscal/) zu bestätigen. Der Algorithmus gewichtet die ersten 8 Ziffern absteigend von 9 bis 2, berechnet die Summe, und die Prüfziffer wird so gewählt, dass die Gesamtsumme durch 11 teilbar ist.
-->

#### Beispiele
Die Burgerservicenummer ist auf der Rückseite vom Personalausweis, auf dem Führerschein und im Reisepass.
 
![ID-Card](https://upload.wikimedia.org/wikipedia/commons/5/5a/Nederlandse_identiteitskaart_2021-II_%28Rug%29.jpg)

- `999999990` : siehe oben
- `123456789` : 
- `987654321` : invalid

#### Prüfzeichensystem
Das verwendete [[MOD-11#i]] Verfahren ist kein [ISO 7064 Sicherheitsverfahren](https://de.wikipedia.org/wiki/ISO/IEC_7064).

#### Quellen
- [Wikipedia (en)](https://en.wikipedia.org/wiki/National_identification_number#Netherlands) 
- [Burgerservicenummer (nl)](https://nl.wikipedia.org/wiki/Burgerservicenummer)
- [taxation-customs.ec.europa.eu](https://taxation-customs.ec.europa.eu/online-services/online-services-and-databases-taxation/tin-taxpayer-identification-number_de) : [[EU-TINsheet_NL.pdf|pdf/TIN_-_country_sheet_NL_de.pdf]]
- [Online-Prüfmodul für TINs](https://ec.europa.eu/taxation_customs/tin/#/check-tin)
