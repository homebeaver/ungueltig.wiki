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

NIF de Personas jurídicas y entidades en general

#### Beispiele
- HR `33392005961` : gültig NASTAVNI ZAVOD ZA JAVNO ZDRAVSTVO DR. ANDRIJA ŠTA, Zagreb
- HR `00000000010` : valide, aber ungültig (theoretisches Minimum)
- HR `99999999994` : valide, aber ungültig (theoretisches Maximum)

#### Länge und Formate
-  elf, nur Ziffern

#### Prüfzeichensystem
Das verwendete [[MOD-11,10]] Verfahren ist ein [ISO 7064 Sicherheitsverfahren](https://de.wikipedia.org/wiki/ISO/IEC_7064).

#### Quellen
- https://taxation-customs.ec.europa.eu/online-services/online-services-and-databases-taxation/tin-taxpayer-identification-number_de
- [Online-Prüfmodul für TINs](https://ec.europa.eu/taxation_customs/tin/#/check-tin)
