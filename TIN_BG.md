<!--- ### TIN_BG --->

### BULGARIEN Einheitliche Personenkennziffer ЕГН
siehe [Wikipedia (bg)](https://bg.wikipedia.org/wiki/%D0%95%D0%B4%D0%B8%D0%BD%D0%B5%D0%BD_%D0%B3%D1%80%D0%B0%D0%B6%D0%B4%D0%B0%D0%BD%D1%81%D0%BA%D0%B8_%D0%BD%D0%BE%D0%BC%D0%B5%D1%80).

Die bulgarische Steuerverwaltungsbehörde (NRA) verwendet eine zehnstellige Ziffernfolge als einheitliche Bürgernummer (EGN). Diese persönlichen Identifikationsnummern sind auf amtlichen bulgarischen Identitätsnachweisen (Pass, Personalausweis, Führerschein) angeführt. 

#### Abkürzungen
- ЕГН : Едѝнният грàждански нòмер

#### Aufbau

Die ersten sechs Ziffern entsprechen dem Geburtsdatum (JJMMTT). Da nur zwei Ziffern für das Geburtsjahr vorgesehen sind, können diese Jahre aus verschiedenen Jahrhunderten repräsentieren; beispielsweise kann 08 sowohl für 1908 als auch für 2008 stehen. Um das Datum eindeutig zu bestimmen, wird der Monat anders kodiert. Er wird nur für die Jahre von 1900 bis 1999 mit seinen Ziffern dargestellt. Für andere Jahre wird der Monat wie folgt kodiert:
- Für alle, die vor dem 1. Januar 1900 geboren wurden, wird die Zahl 20 zum Monat addiert.
- Für alle, die nach dem 31. Dezember 1999 bis zum 31. Dezember 2099 geboren wurden, wird die Zahl 40 zum Monat addiert.

Die nächsten drei Ziffern ( siebte , achte und neunte ) geben Auskunft über die Region in Bulgarien und die Geburtenreihenfolge, wobei die siebte und achte Ziffer je nach Region zufällig generiert werden und die neunte Ziffer für einen Jungen gerade und für ein Mädchen ungerade ist. 

Die zehnte Ziffer ist eine Prüfziffer und wird nach folgendem Algorithmus berechnet:


Gebräuchlich sind die folgenden Schreibweisen:

- JJ MM TT 999 97
- JJ MM TT 999-97
- JJ.MM.TT-999.97 : diese Schreibweise wird im Pers.Ausweis benutzt
- JJMMTT99997

#### Beispiele

![ID-Card](https://upload.wikimedia.org/wikipedia/commons/thumb/7/75/Bulgarian_identity_card_02.jpg/500px-Bulgarian_identity_card_02.jpg)

- `95.02.28-998.74` : siehe Bild oben 
- `85 07 30 033 28`
- `17 07 30 033 84`

#### Prüfzeichensystem
Die verwendete Variante des [[MOD 97-10]] Verfahrens ist kein [ISO 7064 Sicherheitsverfahren](https://de.wikipedia.org/wiki/ISO/IEC_7064). Die Prüfzeichen werden wie bei [[VATIN_BE]] berechnet.

#### Quellen
- https://taxation-customs.ec.europa.eu/online-services/online-services-and-databases-taxation/tin-taxpayer-identification-number_de
- [Online-Prüfmodul für TINs](https://ec.europa.eu/taxation_customs/tin/#/check-tin)
