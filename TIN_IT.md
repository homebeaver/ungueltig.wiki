<!--- ### TIN_IT --->

### ITALIEN Codice fiscale
Die einzige zulässige TIN ist die von der Finanzbehörde (Agenzia delle Entrate) zugewiesene. Keine andere Einrichtung ist zur Erstellung von Softwareprogrammen zur Berechnung von TINs oder zur Ausstellung von TIN-Karten berechtigt.  

#### Abkürzungen

#### Aufbau
Codice Fiscale wird aus Name, Vorname, Geburtsdatum, Geschlecht und Geburtsort errechnet. Bei diesem Verfahren sind Dubletten möglich. Diese Fälle, [Omocodia](https://it.wikipedia.org/wiki/Omocodia) genannt, werden im Steuerregister eliminiert. Eine TIN ist gültig, wenn sie im von der Agenzia delle Entrate verwalteten italienischen Steuerregister eingetragen ist.

- `SSSNNN99M99Z999P` : 16 Zeichen (mit maximal 7 Ziffern)  
- `SSSNNN` : Name und Vorname, drei Konsonanten des Nachnamens und drei Konsonanten des Vornamens; 
- `99M99` : Geburtsdatum und Geschlecht <br>
`YY` Jahr ohne Jahrhundert; <br>
`M` Kodierung des Monats A-E, H, L, M, P, R-T (A für Januar, B für Februar, R für Oktober); <br>
`DD` Tag im Monat, bei Frauen wird 40 addiert (damit ist auch das Geschlecht kodiert); 
- `Z999` : Geburtsregion, [Belfiore-Code](https://it.wikipedia.org/wiki/Codice_catastale) (Gemeindeschlüssel des Geburtsortes oder Staates); 
- `P` : Prüfbuchstabe nach einem proprietären Modulo 26 Verfahren.

#### Omocodia
Dubletten werden eliminiert, indem die Ziffern durch Buchstaben ersetzt werden. Das Prüfzeichen wird neu berechnet.

#### Beispiele
Die von Italien vergebenen Codice fiscale sind nicht auf amtlichen Identitätsnachweisen angeführt. Sie ist jedoch auf der Krankenversicherungskarte und auf der TIN-Karte angegeben: 

- `MRTMTT91D08F205J` : aus wikipedia
- `MRYWLM80A01H501H` : valide
- `MRWYLM80A01H501H` : valide, zwei Zeichen vertauscht 
- `MRNLCU00A01H501J` : aus https://it.wikipedia.org/wiki/Omocodia kann eine TIN für Lucio Marano oder Luca Moreno sein. Beide am 1.Jan.00 in Rom geboren.

#### Prüfzeichensystem
Es wird eine proprietäres [[MOD-26]] https://github.com/homebeaver/standard-validator/commit/84f62ee7b951978149cf5d84944f55e22e911a08#diff-6fcacdd56b7b12ac3383727cda84d1aeedf87a572c988b5e617c1546ffb1e121 Verfahren verwendet.

Italien stellt angeblich eine öffentliche Website zur Verifizierung von TINs bereit, unter der sowohl die tatsächliche Existenz einer TIN als auch die Übereinstimmung einer TIN mit den vorliegenden Identitätsdaten werden kann. Zudem kann ein spezielles Softwareprogramm Überprüfung italienischer TINs von der Website der italienischen Finanzbehörde (Agenzia delle Entrate) heruntergeladen werden (zu diesem Zweck auf der linken Seite „Programma“ auswählen). Beides habe ich nicht gefunden.

#### Quellen
- [Wikipedia (en)](https://en.wikipedia.org/wiki/National_identification_number#Italy) 
- [Wikipedia (it)](https://it.wikipedia.org/wiki/Codice_fiscale)
- https://github.com/DavidePastore/codice-fiscale/blob/master/src/Validator.php
- [taxation-customs.ec.europa.eu](https://taxation-customs.ec.europa.eu/online-services/online-services-and-databases-taxation/tin-taxpayer-identification-number_de) : [[EU-TINsheet_IT.pdf|pdf/TIN_-_country_sheet_IT_de.pdf]]
- [Online-Prüfmodul für TINs](https://ec.europa.eu/taxation_customs/tin/#/check-tin)