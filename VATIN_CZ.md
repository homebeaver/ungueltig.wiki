<!--- ### VATIN_CZ --->

### TSCHECHISCHE REPUBLIK daňové identifiační číslo (DIČ) 
Die DIČ ist identisch mit der Steuernummer für die Einkommensteuer (TIN) in Tschechien. Es gibt mehrere Formen mit unterschiedlichen Längen und Formaten:
- 8-stellig : für Unternehmen (legal entities)

drei Formen für Privatpersonen (IČO), aus denen sich das Geburtsdatum und das Geschlecht ableiten lässt ([siehe Personenkennzeichen](https://de.wikipedia.org/wiki/Personenkennzeichen))
- 9-stellig ohne Prüfziffer, Validierung nicht möglich 
- 9-stellig mit Prüfziffer 
- und 10-stellig mit Prüfziffer 

[Check Individual DIC](https://adisspr.mfcr.cz/adis/jepo/epo/dpr/apl_ramce.htm?R=/cgi-bin/adis/idph/int_dp_prij.cgi?ZPRAC=FDPHI2&poc_dic=2&OK=Zobraz) on mfcr.cz/adis

#### Abkürzungen
- DIČ
- IČO : [Identifikační číslo osoby](https://cs.wikipedia.org/wiki/Identifika%C4%8Dn%C3%AD_%C4%8D%C3%ADslo_osoby)
- RČ : [Rodné číslo](https://cs.wikipedia.org/wiki/Rodn%C3%A9_%C4%8D%C3%ADslo) (Geburtsnummer)

#### Freigabe 
- Konstruktionsregeln : NEIN
- Name und Adresse : JA

#### Beispiele
- CZ 04366131 https://iqsub.com/
- CZ `45799504` : gültig Nestlé Česko s.r.o.
- CZ `29042828` : gültig [SVĚT KÁVOVARŮ s.r.o.](https://www.svetkavovaru.cz/kontakty/), STRANČICE
- CZ `00311391` : gültig [CENDIS, s.p.](https://www.cendis.cz/kontakt/), PRAHA
- CZ `24276855` : gültig [JM-Networks, s.r.o.](https://www.jmnet.cz/jak-se-pripojit-firma), PRAHA
- CZ `46505334` : valide und gültig, Skip Events s.r.o. PRAHA 1 - STARÉ MĚSTO. Aus sap.com
- CZ `395601439` `640903926`: valide, aber ungültig. (9-stellig - gleiche Quelle)
- CZ `25123891` : gültig K+K Hotel s.r.o. PRAHA 1 - STARÉ MĚSTO. Aus https://old.formvalidation.io/validators/vat/
- CZ `7103192745` : gültig Josef Mazánek, CHABAŘOVICE (born 71)
- CZ `991231123` `640903926 `: valide, aber ungültig. Gleiche Quelle

Beispiele aus TIN_-_country_sheet_CZ_de.pdf
- `6852294449` : valide 
- `7952290292` : Invalid date 02/29/1979
- `8160010610` : nicht valide CheckDigit falsch 
- `110101111`  : valide, Format ohne Prüfziffer
- `1152291111` : Invalid date 02/29/2011 
- `6956220612` : valide
- `7211240180` : valide

#### Länge und Formate
- acht, neun oder zehn, nur Ziffern 

##### Firmensteuernummer
Firmensteuernummern sind achtstellig : $${\color{red}8 \color{grey}234567 \color{blue}p}$$ 

Die erste Ziffer darf nicht `9` sein, die Letzte ist die Prüfziffer.

##### Steuernummer für Personen
Das neunstellige Format mit Prüfziffer beginnt mit einer '6' : $${\color{black}6 \color{grey}4090392 \color{blue}p}$$

Das neunstellige RČ Format ohne Prüfziffer wird nicht mehr verwendet : $${\color{orange}991231 \color{grey}012}$$ (für Person geboren am 31.12.1899)

Im zehnstelligen RČ Format ist Geburtsdatum und Geschlecht kodiert : $${\color{orange}901231 \color{grey}012 \color{blue}p}$$
- die ersten zwei Ziffern kodieren das Geburtsjahr `yy`, `yy>=54` : `19yy` , sonnst `20yy`
- die nächsten zwei Ziffern kodieren Geburtsmonat und Geschlecht, bei Frauen wird zum Geburtsmonat `50` hinzuaddiert
- die nächsten zwei Ziffern ist der Tag im Monat der Geburt, also `01` bis `31`
- die drei Ziffern vor dem Prüfzeichen, ist eine fortlaufende Nummer für Personen gleichen Geschlechts, die am gleichen Tag geboren sind

#### Prüfzeichensystem
Das verwendete [[MOD 11 Verfahren|MOD 11#Varianten]] ist **kein** [ISO 7064 Sicherheitsverfahren](https://de.wikipedia.org/wiki/ISO/IEC_7064).

#### Quellen
- [sap.com](https://help.sap.com/docs/SUPPORT_CONTENT/crm/3354674656.html)
- [BMF_UID_Konstruktionsregeln.pdf bmf.gv.at](https://www.bmf.gv.at/dam/jcr:9f9f8d5f-5496-4886-aa4f-81a4e39ba83e/BMF_UID_Konstruktionsregeln.pdf) : Einer Veröffentlichung der Konstruktionsregeln der tschechischen Umsatzsteuer Identifikationsnummern wurde nicht zugestimmt. 
- [kurzy.cz rodne-cislo-validace](https://www.kurzy.cz/vypocet/rodne-cislo-validace/)


