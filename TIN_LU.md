<!--- ### TIN_LU --->

### LUXEMBURG Tax Identification Number
In Luxemburg werden zurzeit keine TIN im eigentlichen Sinn vergeben, doch seit dem Gesetz vom 19. Juni 2013 wird eine 13-stellige Identifikationsnummer vergeben an alle natürlichen Personen, 

- die im Melderegister einer Gemeinde eingetragen sind, 
- die dem Gesetz entsprechend in einer Akte einer öffentlichen Verwaltung eingetragen sind, 
- die die luxemburgische Staatsangehörigkeit besitzen und im Ausland wohnen.

Für juristische Personen ist die TIN elfstellig. Angeblich wurde dies im Jahre 2014 geändert und auch juristische Personen haben eine 13-stellige TIN. Das Datum ist das Gründungsdatum der Firma.

#### Abkürzungen

#### Aufbau
<!-- `1234567890P` : 11 Ziffern für juristische Personen obsolet -->
- `YYYYMMDD901LV` : 13 Ziffern für natürliche Personen
- `YYYYMMDD` : Geburtsdatum 
- `901` : Geburtenzähler 
- `LV` : zwei verschiedene Prüfziffern, [[LUHN]] und Verhoeff

Luxembourg uses a 13-digit identification code, existing of the birth date formatted as YYYYMMDD followed by a number XXX ensuring persons born on the same date have a unique national ID, and then a first check on YYYYMMDDXXX using the Luhn10 algorithm, and finally a check using the Verhoeff algorithm.

#### Beispiele
TINs sind im  Sozialversicherungsausweis eingetragen
- `1020304050607` : Quelle: Sozialversicherungsausweis, Datum und Prüfziffern nicht valide
- `1020304050668` : Prüfziffern korrigiert, nicht valide
- `1020123150693` : Datum korrigiert, aber Jahr nicht plausibel, nicht valide
- `2026021550630` : Datum korrigiert, valide
- `1980122200100` : erfunden, valide

#### Prüfzeichensystem
Es gibt drei verschiedene Verfahren, 
- eines für `P` bei juristischen Personen (obsolet)
- zwei, die auf die ersten elf Ziffern bei natürliche Personen angewendet werden: [[LUHN]] und Verhoeff

#### Quellen
- [Wikipedia (en)](https://en.wikipedia.org/wiki/National_identification_number#Luxembourg) 
- [[Information on Tax Identification Numbers|pdf/luxembourg-tin.pdf]]
- [taxation-customs.ec.europa.eu](https://taxation-customs.ec.europa.eu/online-services/online-services-and-databases-taxation/tin-taxpayer-identification-number_de) : [[EU-TINsheet_LU.pdf|pdf/TIN_-_country_sheet_LU_de.pdf]]
- [Online-Prüfmodul für TINs](https://ec.europa.eu/taxation_customs/tin/#/check-tin)
