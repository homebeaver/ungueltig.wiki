<!--- ### TIN_SK --->

### SLOVAKEI Daňové identifikačné číslo (DIČ)
Die Slowakei weist nur unternehmerisch tätigen (natürlichen und juristischen) Personen, die verpflichtet sind, sich beim örtlichen Finanzamt zu registrieren, eine DIČ zu. Slowakischen Bürgerinnen und Bürgern, die nicht verpflichtet sind, sich beim örtlichen Finanzamt zu registrieren, wird keine TIN zugeteilt, sodass die meisten natürlichen Personen nicht über eine TIN verfügen. Bei natürlichen Personen ohne TIN wird für die Zwecke des automatischen Informationsaustauschs eine eindeutige persönliche Identifikationsnummer verwendet. Diese eindeutige persönliche Identifikationsnummer besteht aus 9 (obsolet) oder 10 Ziffern. 

#### Abkürzungen
- DIČ : Daňové identifikačné číslo
- RČ : Rodné číslo

#### Aufbau RČ
- `YYMMDD/XXXX` : zehn Ziffern, Für den Zweck der elektronischen Datenverarbeitung sollte die TIN als Block ohne Schrägstrich angegeben werden

#### Beispiele
Die DIČ ist auf allen Steuerdokumenten angegeben. Sie ist nicht öffentlich.
Die eindeutige persönliche Identifikationsnummer RČ (mit der TIN vergleichbare Nummer für die Zwecke des automatischen Informationsaustauschs) ist auf den folgenden Identitätsnachweisen angeführt: 
- Personalausweis
- Reisepass

![ID-Card](https://upload.wikimedia.org/wikipedia/commons/8/8c/Slovak_identity_card_1993_model.jpg)

- `600101/8760` : siehe oben
- `2021896096` : valide, TIN und VATIN
- `4030000007` : valide, VATIN ungültig
- `2022749619` : valide, VATIN ungültig

#### Prüfzeichensystem
Das verwendete einfache [[MOD 11#wert]] Verfahren ist **kein** [ISO 7064 Sicherheitsverfahren](https://de.wikipedia.org/wiki/ISO/IEC_7064). Der Wert der Nummer muss ohne Rest durch `11` teilbar sein. Die Prüfziffer `0` kann daher entfallen.

#### Quellen
- [Wikipedia (en)](https://en.wikipedia.org/wiki/National_identification_number#Slovakia) 
- [Wikipedia DIČ (sk)](https://sk.wikipedia.org/wiki/Da%C5%88ov%C3%A9_identifika%C4%8Dn%C3%A9_%C4%8D%C3%ADslo)
- [Wikipedia Rodné číslo (sk)](https://sk.wikipedia.org/wiki/Rodn%C3%A9_%C4%8D%C3%ADslo)
- [taxation-customs.ec.europa.eu](https://taxation-customs.ec.europa.eu/online-services/online-services-and-databases-taxation/tin-taxpayer-identification-number_de) : [[EU-TINsheet_SK.pdf|pdf/TIN_-_country_sheet_SK_de.pdf]]
- [Online-Prüfmodul für TINs](https://ec.europa.eu/taxation_customs/tin/#/check-tin)
