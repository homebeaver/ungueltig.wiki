<!--- ### TIN_DE --->

### DEUTSCHLAND persönliche Steuer-Identifikationsnummer (TIN)
Die neue TIN wird natürlichen Personen seit 2008 ausgestellt und besteht aus 11 Ziffern. Diese TIN wird die alte TIN in Zukunft ersetzen (Steuernummer). Derzeit sind jedoch beide Nummern rechtsgültig. Die TIN geht nicht aus amtlichen Identitätsnachweisen hervor.

#### Abkürzungen
- IdNr oder Steuer-IdNr

#### Aufbau

Die Steueridentifikationsnummer ist eine elfstellige Ziffernfolge, die elfte Stelle ist eine Prüfziffer. Die Steuer-IdNr muss folgenden Kriterien entsprechen:
- Keine führenden Nullen erlaubt, außer es ist eine Testidentifikationsnummer
- Die elfte Ziffer ist eine Prüfziffer und wird aus den Stellen 1 – 10 nach einem bestimmten Algorithmus, siehe Kasten „Algorithmus zur Berechnung der Prüfziffer“ (ELSTER-doku) berechnet
- In den ersten 10 Stellen der Identifikationsnummer muss genau eine Ziffer doppelt oder dreifach vorkommen.
- Existieren drei gleiche Ziffern an den Positionen 1 bis 10, dürfen diese gleichen Ziffern niemals an direkt aufeinander folgenden Stellen stehen.


#### Beispiele
- `02476291358` : TestID da führende 0, doppelte Ziffer : 2
- `86095742719` : doppelte Ziffer : 7
- `47036892816` : doppelte Ziffer : 8
- `65929970489` : keine doppelte Ziffer, dreifache Ziffer : 9
- `57549285017` : keine doppelte Ziffer, dreifache Ziffer : 5
- `25768131411` : keine doppelte Ziffer, dreifache Ziffer : 1

- `12720320213` : hat zwei Ziffer doppelt 0 und 1 (!) und wurde angeblich vergeben <!-- gschnaid -->

#### Prüfzeichensystem
Das verwendete Variante des [[MOD-11,10]] Verfahrens ist ein [ISO 7064 Sicherheitsverfahren](https://de.wikipedia.org/wiki/ISO/IEC_7064).

#### Quellen
- Konstruktionsregeln veröffentlicht in Bayerisches Landesamt für Steuern [elster.de (pdf)](https://download.elster.de/download/schnittstellen/Pruefung_der_Steuer_und_Steueridentifikatsnummer.pdf).
- [Wikipedia](https://de.wikipedia.org/wiki/Steuerliche_Identifikationsnummer)
- [taxation-customs.ec.europa.eu](https://taxation-customs.ec.europa.eu/online-services/online-services-and-databases-taxation/tin-taxpayer-identification-number_de) : [[EU-TINsheet_DE.pdf|pdf/TIN_-_country_sheet_DE_de.pdf]]
- [Online-Prüfmodul für TINs](https://ec.europa.eu/taxation_customs/tin/#/check-tin)
