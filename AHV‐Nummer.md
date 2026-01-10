<!-- ### AHV-Nummer-->

### Eidgenössische Alters- und Hinterlassenenversicherungsnummer

Versichertennummer für alle in der Schweiz wohnhaften oder erwerbstätigen Personen.

#### Struktur
Eine vollständige Beschreibung der Versichertennummer wurde vom Bundesamtes für Sozialversicherung herausgegeben

TODO

#### Prüfziffer
- Die Ziffernfolge wird von links nach rechts mit `5, 4, 3, 2, 7, 6, 5, 4, 3, 2` gewichtet.
- Die Produkte werden summiert.
- Von der Summe wird der volle Rest zur nächst niedrigeren durch 11 teilbaren Zahl (modulo 11) bestimmt.
- Die Prüfziffer ergibt sich durch die Subtraktion des ganzahligen Divisionsrestes von 11.

- Ist die Differenz 11 (Rest = 0), gilt p = 0
- Ist die Differenz 10 (Rest = 1), so wird die AHV verworfen und eine neue Ordnungsnummer vergeben.

Beispiel `123.45.678.11p`

#### Bemerkungen


#### Referenzen
- [Die Versichertennummer, Broschüre des Bundesamtes für Sozialversicherung, 1994](https://web.archive.org/web/20250121044127/http://www.pruefziffernberechnung.de/Originaldokumente/Index.shtml#VersNr)
- AHV-Coder, Programm zur Berechnung der AHV: [http://WWW.Village.CH/~aeschbacher/ahv.html](https://web.archive.org/web/20250121044127/http://www.village.ch/~aeschbacher/ahv.html)
- Onlineberechnung der AHV [http://WWW.Gamedays.CH/apps/ahv/](https://web.archive.org/web/20250121044127/http://www.gamedays.ch/apps/ahv/)

#### Quelle
- [[pruefziffernberechnung|Quelle#pruefziffernberechnung]]