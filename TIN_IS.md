<!--- ### TIN_IS --->

### ISLAND kennitala
Island ist kein EU-Land. Die TIN ist 10-stellig, gleichermaßen für natürliche und juristische Personen.

PZ ist an vorletzter Stelle!

#### Abkürzungen

#### Aufbau
Eine kennitala besteht aus zehn Ziffern, dem Geburtsdatum, einem Trennzeichen, einer Zufallszahl, der Prüfziffer und einem Jahrhundertzeichen:
- `DDMMYY-NNPc` : zehn Zeichen 
- `DDMMYY` der Geburts- oder Gründungstag, für juristische Personen wird 40 addiert
- `P` Prüfzeichen, nach mod-11 Verfahren aus den ersten 8 Ziffern berechnet
- `c` : 8, 9, 0 für das Jahrhundert (fließt nicht in die Prüfziffer)

#### Beispiele
Die kennitala findet man im Pass, Führerschein und auf der Rückseite vom  Personalausweis: 
 
![ID-Card](https://upload.wikimedia.org/wikipedia/commons/e/ef/2024_Iceland_ID_card_%28Nafnsk%C3%ADrteini%29_-_back.png)

- `121212-1239` : siehe oben, nicht valide
- `120160-3389` : Wikipedia

#### Prüfzeichensystem
Das verwendete [[MOD-11#234567]] Verfahren ist kein [ISO 7064 Sicherheitsverfahren](https://de.wikipedia.org/wiki/ISO/IEC_7064).
Etwas Unklarheit herrscht bei der Behandlung des Modulowertes 10:
- auf Kennitala wiki Seite wird bei 10 die Prüfziffer `0`
- laut Science web wird bei 10 keine Prüfziffer vergeben, das schreibt auch teppo

#### Quellen
- [Wikipedia (en)](https://en.wikipedia.org/wiki/National_identification_number#Iceland) 
- [Kennitala (is)](https://is.wikipedia.org/wiki/Kennitala)
- [Science web (is)](https://www.visindavefur.is/svar.php?id=183#)
- https://tarkistusmerkit.teppovuori.fi/tarkmerk.htm#kennitala
