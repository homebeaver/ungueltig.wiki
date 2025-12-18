<!-- ### standard-validator -->

### standard-validator

Das Programmpaket [apache commons-validator](http://commons.apache.org/proper/commons-validator/) ist etwas US-lastig. Seit Jahren wurden keine neuen Funktionen hinzugefügt. Der Vorschlag zur Erweiterung mit Validatoren zu europäischen Steuernummern wurde abgelehnt weil man Wartungsaufwand vermeiden will.


Der standard-validator erweitert den commons-validator um die Implementierung der [[ISO IEC_7064]]-Norm. Das Programmpaket berechnet und validiert 
- alle europäischen [[VATIN]] Umsatzsteuer-Nummern
- [[TIN]]s
- chemische Nummern: 
- [EAN/UPC](https://de.wikipedia.org/wiki/Universal_Product_Code)
- US-Bankleitzahlen [[ABA RTN]]
- Internationale Wertpapierkennnummer [ISIN](https://de.wikipedia.org/wiki/Internationale_Wertpapierkennnummer)
- US-Wertpapier Nummer ([CUSIP](https://de.wikipedia.org/wiki/Committee_on_Uniform_Security_Identification_Procedures))
- GB-Wertpapier Nummer [SEDOL](https://de.wikipedia.org/wiki/Stock_Exchange_Daily_Official_List)
- Verhoeff Prüfziffer 

und Codes ohne Prüfziffern
- [Date-, TimeValidator](https://commons.apache.org/proper/commons-validator/apidocs/org/apache/commons/validator/routines/package-summary.html#date)
- Domain Name
- Email 
- IP Address
- [Numeric Validators](https://commons.apache.org/proper/commons-validator/apidocs/org/apache/commons/validator/routines/package-summary.html#numeric)
- URL

[[standard-validator]] erweitert commons-validator weitgehend.