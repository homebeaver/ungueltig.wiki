<!--- ### TIN_NO --->

### NORWEGEN fødselsnummer
Norwegen ist kein EU-Land. Die zehnstellige fødselsnummer endet mit zwei Prüfziffern. Ab 2032 wird sich das ändern!
_In 2017, the Norwegian Ministry of Finance approved changes to the numbering system. After the changes, the number will no longer indicate gender, and the first check digit will be 'released' to become part of the individual number._

#### Abkürzungen

#### Aufbau
Eine fødselsnummer besteht aus elf Ziffern, die in zwei Hauptteile unterteilt sind: das Geburtsdatum (sechs Ziffern) und die persönliche Identifikationsnummer (fünf Ziffern).
- `DDMMYYZZGPP` : zehn Zeichen 
- `DDMMYY` der Geburtstag 
- `ZZG` individuelle Nummer, gerade für weiblich
- `PP` Prüfzeichen, nach zwei mod-11 Verfahren berechnet
- `376189452` : Gewichte für p1 (von links)
- `5432765432` : Gewichte für p2, `234567` von rechts

p1 = 11 - ((3 ×d1 + 7 ×d2 + 6 ×m1 + 1 ×m2 + 8 ×y1 + 9 ×y2 + 4 ×z1 + 5 ×z2 + 2 ×g3 ) mod 11)

p2 = 11 - ((5  × d1 + 4 ×  d2 + 3  ×  m1 + 2 ×  m2 + 7 ×  y1 + 6 × y2 + 5 ×  z1 + 4 ×  z2 + 3 ×  g3 + 2 ×  k1 ) mod 11).

#### Beispiele
Die TIN findet man auf der Rückseite vom Personalausweis: 
 
![ID-Card](https://upload.wikimedia.org/wikipedia/commons/thumb/1/12/Norwegian_national_identity_card_%28back%29.png/960px-Norwegian_national_identity_card_%28back%29.png)

- `230456 12345` : siehe oben, invalid cd
- `020161 26007` : [matematikk.org](https://web.archive.org/web/20070815200826/http://www.matematikk.org/pub/mattetekst/Persnr/)
- `091285 17526` : teppo

#### Prüfzeichensystem
Das verwendete zweistufige MOD-11 Verfahren ist kein [ISO 7064 Sicherheitsverfahren](https://de.wikipedia.org/wiki/ISO/IEC_7064).

#### Quellen
- [Wikipedia (en)](https://en.wikipedia.org/wiki/National_identification_number#Norway)
- [fødselsnummer (no)](https://no.wikipedia.org/wiki/F%C3%B8dselsnummer)
- https://tarkistusmerkit.teppovuori.fi/tarkmerk.htm#f-num
