<!--- ### TIN_ES --->

### SPANIEN Número de identificación fiscal (NIF)

weitgehend wie [[VATIN_ES]]

#### Abkürzungen
- NIF : [Número de identificación fiscal](https://es.wikipedia.org/wiki/N%C3%BAmero_de_identificaci%C3%B3n_fiscal)
- DNI : [Documento nacional de identidad (Personalausweis)](https://es.wikipedia.org/wiki/Documento_de_identidad#Espa%C3%B1a)
- NIE : [Número de identidad de extranjero](https://es.wikipedia.org/wiki/N%C3%BAmero_de_identidad_de_extranjero)

#### Aufbau
- neun Stellen, die erste oder die letzte Stelle kann ein Buchstabe sein und gibt einen Hinweis auf das Format.

- erste Stelle numerisch : Privatperson, die TIN ist mit der Personenkennzahl des Personalausweises DNI identisch, das Prüfzeichen wird per MOD 23 berechnet.
- erste Stelle einer der Buchstaben `KLM` : für Personen unter 14 Jahren ohne DNI (K), im Ausland lebende Spanier (L), Ausländer ohne NIE (M). Prüfzeichen wird ebenfalls per MOD 23 berechnet.
- erste Stelle einer der Buchstaben `XYZ` : [NIE](https://es.wikipedia.org/wiki/N%C3%BAmero_de_identidad_de_extranjero) (==TIN), das Prüfzeichen wird per MOD 23 berechnet.
- bei anderen Buchstaben handelt sich um eine Firmensteuernummer (NIF de Personas jurídicas y entidades en general). Das Prüfzeichen wird per [[LUHN]] berechnet und kann ein Buchstabe sein:  $${\color{orange}A \color{grey}1234567 \color{blue}P}$$  (Firmensteuernummer)

#### Beispiele

siehe  [[VATIN_ES]]

#### Quellen
- [taxation-customs.ec.europa.eu](https://taxation-customs.ec.europa.eu/online-services/online-services-and-databases-taxation/tin-taxpayer-identification-number_de) : [[EU-TINsheet_ES.pdf|pdf/TIN_-_country_sheet_ES_de.pdf]]
- [Online-Prüfmodul für TINs](https://ec.europa.eu/taxation_customs/tin/#/check-tin)
