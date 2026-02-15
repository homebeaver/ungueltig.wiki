<!--- ### TIN_HU --->

### UNGARN adóazonosító jel
Ungarn stellt sowohl natürlichen als auch juristischen Personen TINs aus. Für natürlichen Personen heißt die TIN „adóazonosító jel“. Die TIN ist auf dem Chip des aktuellen Personalausweises gespeichert.

Eine natürliche Person erhält eine TIN-Karte spätestens, wenn sie ein steuerpflichtiges Einkommen erhält oder staatliche Subventionen beantragt. Die Zahlstelle muss diese Nummer in den Zahlungsunterlagen angeben. 

#### Abkürzungen
- ÁFA : Umsatzsteuer
- adóazonosító jel : 10 Ziffern
- Adószám : 11-stellige Steuernummer für jur.Personen `xxxxxxxp-y-zz`

#### Aufbau adóazonosító jel
- $${Z_1 Z_2 \ldots Z_7 Z_8 Z_9 \color{blue}p}$$ : 10 Ziffern. beginnend mit const `8` : `8gebtt999p`
- `gebtt` : Geburtsdatum als Anzahl der Tage seit dem 1. Januar 1867, bei `36500` entspricht das dem 8. Dezember 1966
- `999` : Geburtenzähler, um am selben Tag Geborene zu unterscheiden 
- `p` : Die Prüfziffer wird gebildet, indem die ersten Ziffern jeweils mit der entsprechenden Position in der TIN multipliziert werden (erste Ziffer mit 1, zweite mit 2 usw.). Die Summe dieser Produkte wird durch 11 geteilt; der Rest der Division entspricht `p` an der zehnten Stelle. Ein Geburtenzähler wird nicht vergeben, wenn der Rest der Division durch 11 gleich 10 ist.
    
$${ \left( \sum_{i=1}^9 i \cdot Z_i \right) \space {mod} \space 11 = \color{blue}p }$$

#### Aufbau Adószám
- `1234567p-y-zz` : sieben Ziffern und Prüfziffer, die sich nur aus den ersten 7 Ziffern berechnet (wie bei [[VATIN_HU]])
- `y` : Umsatzsteuercode 1..5 (ÁFA-kódok)
- `zz` : Territorialcode 02..51 (Területi kódok)

#### Beispiele
Die TIN wird nicht auf amtlichen Identitätsnachweisen aufgeführt, sondern auf der ungarischen TIN Karte. Bei Personalausweisen, die nach dem 1.1.2016 ausgestellt wurden, ist die TIN auf dem Chip gespeichert. 
 
- `8234560018` : erfunden, valide
- `8400000021` : 2te Person am 8. Juli 1976 geboren 
- `10663103-2-18` : aus https://innowest.hu/hu/impresszum/
- `12188224-2-43` : aus https://iranyasereg.hu/impresszum
- `21588017-2-44` : aus https://www.lidl.hu/c/impresszum/

#### Prüfzeichensystem
<!-- in chrom funktioniert der link: -->
Es wird eine Variante des [[MOD 11 Verfahrens|MOD-11#ileft]] verwendet.

#### Quellen
- [Wikipedia (hu) Adóazonosító jel](https://hu.wikipedia.org/wiki/Ad%C3%B3azonos%C3%ADt%C3%B3_jel)
- [Wikipedia (en) National_identification_number](https://en.wikipedia.org/wiki/National_identification_number#Hungary) 
- [Wikipedia (hu) Adószám](https://hu.wikipedia.org/wiki/Ad%C3%B3sz%C3%A1m)
- [taxation-customs.ec.europa.eu](https://taxation-customs.ec.europa.eu/online-services/online-services-and-databases-taxation/tin-taxpayer-identification-number_de) : [[EU-TINsheet_HU.pdf|pdf/TIN_-_country_sheet_HU_de.pdf]]
- [Online-Prüfmodul für TINs](https://ec.europa.eu/taxation_customs/tin/#/check-tin), verifiziert keine TINs für jur.Personen
