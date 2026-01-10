<!-- ### AHV-Nummer-->

### Eidgenössische Alters- und Hinterlassenenversicherungsnummer

Versichertennummer für alle in der Schweiz wohnhaften oder erwerbstätigen Personen.

#### Struktur
Eine vollständige Beschreibung der Versichertennummer wurde vom Bundesamtes für Sozialversicherung herausgegeben

TODO:

Länge | Struktur
-- | --
11 | StammnummerOrdnungsnr.PZa1a2a3.j1j2.qt1t2.Xnp | a1 | a2 | a3 | . | j1 | j2 | . | q | t1 | t2 | . | X | n | p

a1 | a2 | a3 | . | j1 | j2 | . | q | t1 | t2 | . | X | n | p
a :100-999Alphabetsgruppe des Familiennamnesj :00-99Geburtsjahrq :1-8Quartal 1-4 männlich 5-8 weiblicht :00-93Tag im Quartal 00 = Geburtsdatum unbekannt Jeder Monat zählt mit 31 Tagenx :Laufende Nummer für Personenmit gleicher Stammnummer. Wird nur von derZentralen Ausgleichsstelle der AHV vergeben.n :1-8Nationalität: 1-4 schweizerisch 5-8 Eingebürgerte und Ausländer | a : | 100-999 | Alphabetsgruppe des Familiennamnes | j : | 00-99 | Geburtsjahr | q : | 1-8 | Quartal 1-4 männlich 5-8 weiblich | t : | 00-93 | Tag im Quartal 00 = Geburtsdatum unbekannt Jeder Monat zählt mit 31 Tagen | x : |   | Laufende Nummer für Personenmit gleicher Stammnummer. Wird nur von derZentralen Ausgleichsstelle der AHV vergeben. | n : | 1-8 | Nationalität: 1-4 schweizerisch 5-8 Eingebürgerte und Ausländer
a : | 100-999 | Alphabetsgruppe des Familiennamnes
j : | 00-99 | Geburtsjahr
q : | 1-8 | Quartal 1-4 männlich 5-8 weiblich
t : | 00-93 | Tag im Quartal 00 = Geburtsdatum unbekannt Jeder Monat zählt mit 31 Tagen
x : |   | Laufende Nummer für Personenmit gleicher Stammnummer. Wird nur von derZentralen Ausgleichsstelle der AHV vergeben.
n : | 1-8 | Nationalität: 1-4 schweizerisch 5-8 Eingebürgerte und Ausländer

Länge	Struktur
11	
Stammnummer		Ordnungsnr.	PZ
a1	a2	a3	.	j1	j2	.	q	t1	t2	.	X	n	p
a :	100-999	[Alphabetsgruppe des Familiennamnes](https://web.archive.org/web/20250121044127/http://www.pruefziffernberechnung.de/Begleitdokumente/Alphabetgruppe-CH.shtml)
j :	00-99	Geburtsjahr
q :	1-8	Quartal
 1-4 männlich
 5-8 weiblich
t :	00-93	Tag im Quartal
 00 = Geburtsdatum unbekannt
 Jeder Monat zählt mit 31 Tagen
x :		Laufende Nummer für Personen
mit gleicher Stammnummer. Wird nur von der
Zentralen Ausgleichsstelle der AHV vergeben.
n :	1-8	Nationalität:
 1-4 schweizerisch
 5-8 Eingebürgerte und Ausländer

#### Prüfziffer
- Die Ziffernfolge wird von links nach rechts mit `5, 4, 3, 2, 7, 6, 5, 4, 3, 2` gewichtet.
- Die Produkte werden summiert.
- Von der Summe wird der volle Rest zur nächst niedrigeren durch 11 teilbaren Zahl (modulo 11) bestimmt.
- Die Prüfziffer ergibt sich durch die Subtraktion des ganzahligen Divisionsrestes von 11.

- Ist die Differenz 11 (Rest = 0), gilt p = 0
- Ist die Differenz 10 (Rest = 1), so wird die AHV verworfen und eine neue Ordnungsnummer vergeben.

Beispiel `123.45.678.11p`

#### Bemerkungen
[wikipedia](https://de.wikipedia.org/wiki/Sozialversicherungsnummer#AHV-Nummer)

#### Referenzen
- [Die Versichertennummer, Broschüre des Bundesamtes für Sozialversicherung, 1994](https://web.archive.org/web/20250121044127/http://www.pruefziffernberechnung.de/Originaldokumente/Index.shtml#VersNr)
- AHV-Coder, Programm zur Berechnung der AHV: [http://WWW.Village.CH/~aeschbacher/ahv.html](https://web.archive.org/web/20250121044127/http://www.village.ch/~aeschbacher/ahv.html)
- Onlineberechnung der AHV [http://WWW.Gamedays.CH/apps/ahv/](https://web.archive.org/web/20250121044127/http://www.gamedays.ch/apps/ahv/)

#### Quelle
- [[pruefziffernberechnung|Quelle#pruefziffernberechnung]]