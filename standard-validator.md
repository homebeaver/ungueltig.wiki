<!-- ### standard-validator -->

### standard-validator

Das Projekt [standard-validator](https://github.com/homebeaver/standard-validator?tab=readme-ov-file) erweitert den apache validator und implementiert alle Algorithmen der [[ISO IEC_7064]], der [[ICAO|MOD 10#731]] und die der [[LUHN]]-Norm.

Das Programmpaket [apache commons-validator](http://commons.apache.org/proper/commons-validator/) ist etwas US-lastig und wird seit Jahren nur verwaltet. Es wurden keine neuen Funktionen hinzugefügt. Der Vorschlag zur Erweiterung mit Validatoren zu Leitweg-ID, französischen Handelsregister- und [europäischen Steuernummern](https://github.com/apache/commons-validator/pull/271) wurde nach langer Wartezeit abgelehnt weil man Wartungsaufwand scheut.

Das [standard-validator](https://mvnrepository.com/artifact/io.github.homebeaver/standard-validator) jar- Artefakt berechnet und validiert
- [[Kreditkarten|CreditCard]] Nummern
- Nummern von [[Reisedokumenten|ICAO9303]] und Führerscheinen
- Miles & More Kartennummern, [[Bahncard (auch ÖBB Vorteilscard)|Bahncard]]
- [[IBAN]]s und US-Bankleitzahlen [[ABA RTN]]
- [[Kreditorreferenz]] ([RF Creditor Reference](https://de.wikipedia.org/wiki/Strukturierte_Kreditorreferenz), ISO-11649)
- alle europäischen [[VATIN]] Umsatzsteuer-Nummern
- Steuernummern [[TIN]]s aus AT, DE, HR, ES, ...
- französische Handelsregister [[SIREN und SIRET|SIRENE]] Nummern
- chemische Nummern: [[CAS|CAS Nummer]], [[EC index number|ECIndexNumber]] für Gefahrenstoffe und [[EG‐Nummer]] im Chemikalienrecht
- [[IMO Schiffsnummer]]n
- [[Leitweg-ID]] für elektronische Rechnungen 
- Rechtsträger-Kennung [LEI (Legal Entity Identifier)](https://de.wikipedia.org/wiki/Legal_Entity_Identifier),  ISO-17442

#### package Struktur
Da `standard-validator.jar` den commons.validator von apache erweitert, sind alle packages gleich benannt und genauso strukturiert. Wichtig ist der Unterschied zwischen den Paketen [validator.routines.checkdigit](https://homebeaver.github.io/standard-validator/apidocs/org/apache/commons/validator/routines/checkdigit/package-summary.html) und [validator.routines](https://homebeaver.github.io/standard-validator/apidocs/org/apache/commons/validator/routines/package-summary.html).

In `validator.routines.checkdigit` sind Verfahren zur Berechnung und zum Validieren von Prüfziffern implementiert, nicht aber die Struktur der codes. Alle Verfahren implementieren das Interface [CheckDigit](https://homebeaver.github.io/standard-validator/apidocs/org/apache/commons/validator/routines/checkdigit/CheckDigit.html#method-summary) mit den Methoden `calculate(code)` und `isValid(code)`.

Die Validatoren in `validator.routines` prüfen die Struktur und die Pfüfziffer.

#### java Dokumentation

[standard-validator 2.10.6 (Feb 2026)](https://homebeaver.github.io/standard-validator/apidocs/index.html)