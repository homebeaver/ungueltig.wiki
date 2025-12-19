<!-- ### commons-validator -->

### org.apache.commons-validator

Den [apache commons-validator](http://commons.apache.org/proper/commons-validator/) gibt es seit 2003.
Das Programmpaket berechnet und validiert 
- [[Kreditkarten|CreditCard]] Nummern
- [[IBAN]]s
- ISBNs und ISSNs
- [EAN/UPC](https://de.wikipedia.org/wiki/Universal_Product_Code) Artikelnummern
- US-Bankleitzahlen [[ABA RTN]]
- Wertpapierkennnummern [ISIN](https://de.wikipedia.org/wiki/Internationale_Wertpapierkennnummer) ([US-CUSIP](https://de.wikipedia.org/wiki/Committee_on_Uniform_Security_Identification_Procedures) und [GB-SEDOL](https://de.wikipedia.org/wiki/Stock_Exchange_Daily_Official_List))
- berechnet die [Verhoeff](https://en.wikipedia.org/wiki/Verhoeff_algorithm) Prüfziffer 

und validiert Codes ohne Prüfziffern
- [Date-, TimeValidator](https://commons.apache.org/proper/commons-validator/apidocs/org/apache/commons/validator/routines/package-summary.html#date)
- Domain Name
- Email 
- IP Address
- [Numeric Validators](https://commons.apache.org/proper/commons-validator/apidocs/org/apache/commons/validator/routines/package-summary.html#numeric)
- URL

[[standard-validator]] erweitert commons-validator weitgehend.