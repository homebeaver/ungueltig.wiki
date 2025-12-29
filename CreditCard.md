<!-- ### CreditCard -->

### Kreditkarten

`CreditCardValidator` im [[standard-validator]] validiert VISA, MASTER, AMEX, DINERS, US-DISCOVER und [JCB](https://de.wikipedia.org/wiki/JCB_%28Kreditkartenunternehmen%29)-Karten).

#### [ISO/IEC 7812](https://en.wikipedia.org/wiki/ISO%2FIEC_7812) (Identifikationskarten) 

- Die IIN (Issuer Identification Number) sind die ersten Stellen einer Karte. Sie identifizieren den Aussteller der Karte. Bis 2017 waren es 6 Stellen, der aktueller Standard (seit 2017): 8 Ziffern. Bei Zahlungskarten wird die IIN auch Bank Identification Number (BIN) genannt. 
- Individual Account Identification: Die Nummer des spezifischen Kundenkontos.
- Check Digit: Eine Prüfziffer am Ende (meist nach dem [[Luhn]]-Algorithmus berechnet), um Tippfehler zu erkennen.

Major Industry Identifier (**MII**)
Die allererste Ziffer der Karte verrät sofort, aus welcher Branche der Herausgeber stammt. 
- `1`	Luftfahrt (z. B. AirPlus)
- `2`	Luftfahrt oder andere (künftige) Branchen
- `3`	Reise, Unterhaltung, Banken (z. B. American Express, Diners Club, [JCB](https://de.wikipedia.org/wiki/JCB_%28Kreditkartenunternehmen%29)-Karten)
- `4`	Bank- und Finanzwesen (**Visa**)
- `5`	Bank- und Finanzwesen (Mastercard)
- `6`	Merchandising and banking/financial (US Discover Card, China UnionPay, [Auslaufmodell Maestro](https://de.wikipedia.org/wiki/Maestro-Karte))

Obwohl die IIN technisch jetzt 8 Stellen umfasst, lassen sich viele Karten weiterhin an den ersten Ziffern erkennen:

- **Visa**: Beginnt immer mit einer `4`.
- **Mastercard**: Beginnt mit den Zahlenbereichen `51` bis `55` oder `2221` bis `2720`.
- **American Express**: Beginnt mit `34` oder `37`.
- **Diners Club**: Beginnt oft mit `36` oder `38`.
