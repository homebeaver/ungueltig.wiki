<!-- ### CreditCard -->

### Kreditkarten

`CreditCardValidator` im [[standard-validator]] validiert VISA, MASTER, AMEX, DINERS, US-DISCOVER und [JCB](https://de.wikipedia.org/wiki/JCB_%28Kreditkartenunternehmen%29)-Karten).

Die ersten Stellen einer Zahlungskartennummer werden Bank Identification Number **BIN** genannt. Oder allgemein [[IIN]] (Issuer Identification Number). Die Letzte ist eine Prüfziffer (meist nach dem [[Luhn]]-Algorithmus berechnet).

Obwohl die IIN technisch 8 Stellen umfasst, lassen sich viele Karten weiterhin an den ersten Ziffern erkennen:

![](https://upload.wikimedia.org/wikipedia/commons/f/f9/Credit_card-first_4_digits.jpg)

- **Visa**: Beginnt immer mit einer `4`.
- **Mastercard**: Beginnt mit den Zahlenbereichen `51` bis `55` oder `2221` bis `2720`.
- **American Express**: Beginnt mit `34` oder `37`.
- **Diners Club**: Beginnt oft mit `36` oder `38`.
