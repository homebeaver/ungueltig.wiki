<!-- ### standard-validator -->

### standard-validator

Das Programmpaket [apache commons-validator](http://commons.apache.org/proper/commons-validator/) ist etwas US-lastig. Seit Jahren wurden keine neuen Funktionen hinzugefügt. Der Vorschlag zur Erweiterung mit Validatoren zu europäischen Steuernummern wurde abgelehnt weil man Wartungsaufwand vermeiden will.

Der standard-validator erweitert den commons-validator um die Implementierung der [[ISO IEC_7064]]-Norm. Das Programmpaket berechnet und validiert 
- alle europäischen [[VATIN]] Umsatzsteuer-Nummern
- Steuernummern [[TIN]]s aus ...
- französische [[SIREN und SIRET|SIRENE]] Codes
- chemische Nummern: [[CAS|CAS Nummer]], [[EC index number|ECIndexNumber]] für Gefahrenstoffe und [[EG‐Nummer]] im Chemikalienrecht
- [[IMO Schiffsnummer]]n
- [[Leitweg-ID]] für elektronische Rechnungen 
- die Rechtsträger-Kennung [LEI (Legal Entity Identifier)](https://de.wikipedia.org/wiki/Legal_Entity_Identifier), normiert in ISO-17442 ([[Auszug 3/6|image/ISO-17442-2019.pdf]])
- [RF Creditor Reference](https://de.wikipedia.org/wiki/Strukturierte_Kreditorreferenz), ISO-11649
