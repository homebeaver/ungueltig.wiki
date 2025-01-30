<!--- ### VATIN_NL --->

### BTW-identificatienummer 
Die VATIN btw-identificatie (BTW-id) hat den gleichen Aufbau wie die OB-Nummer, nur mit NL Präfix. Die OB-Nummer besteht aus der [Bürgerservicenummer](https://www.belastingdienst.nl/wps/wcm/connect/de/privatpersonen/inhalt/was-ist-die-buergerservicenummer). Diese ist eine Nummer für alle, die etwas mit den niederländischen Behörden zu tun haben. 

Besonderheiten:
- seit 2020 gibt es zwei verschiedene Validierungsverfahren bei gleichem Format
- die Prüfziffer ist je nach Verfahren **einstellig** vor dem `B` oder **zweistellig** am Ende

#### Abkürzungen

- BTW : belasting toegevoegde waarde
- OB-Nummer : omzetbelastingnummer
- BSN : burgerservicenummer

#### Freigabe 
- Konstruktionsregeln : JA
- Name und Adresse : JA

#### Beispiele

- NL `123456782B12` , `010000446B01` : valide, aber ungültig 
- NL `003660564B01` : gültig STAM + DE KONING BOUW B.V. EINDHOVEN
- NL `004495445B01` : gültig OPENJONGERENVERENIGING DE KOORNBEURS, DELFT
- NL `809944686B01` , `803872987B01` : valide, aber ungültig 
- `NL004350351B91` : gültig nach dem seit 2020 erweiterten Verfahren

#### Länge und Formate

zwölf Zeichen, neun Ziffern, die Neunte ist Prüfziffer beim [[MOD 11 Verfahrens|MOD 11#i]], die letzen drei Zeichen `B` und eine Subnummer spielen für die MOD 11 Validierung keine Rolle.

Uw ob-nummer ziet er zo uit:

- 9 cijfers. Bent u zzp'er, dan zijn dit de 9 cijfers van uw burgerservicenummer (bsn)
- de letter B
- 2 cijfers, ook wel 'subnummer' genoemd

#### Prüfzeichensystem
Ab 01.01.2020 gibt es zwei Validierungsverfahren

1. Die Variante des [[MOD 11 Verfahrens|MOD 11#i]] mit $${ G_i = i }$$ ist kein [ISO 7064 Sicherheitsverfahren](https://de.wikipedia.org/wiki/ISO/IEC_7064). Die Prüfziffer steht an der neunten Position (vor dem `B`), `X` wird nicht vergeben.
2. Seit 2020 wird zusätzlich das [[MOD 97 Verfahren|MOD-97-10]] verwendet. Die Prüfziffer ist zweistellig und steht hinter dem `B`. Für die Berechnung/Validierung wird die gesamte Nummer verwendet, einschliesslich des vorangestellten `NL`.

#### Quellen

- [BMF_UID_Konstruktionsregeln-Nov-2020.pdf bmf.gv.at](https://www.bmf.gv.at/dam/bmfgvat/finanzonline/fuer-softwarehersteller/sonstige-erklaerungen/Zusammenfassende-Meldung/BMF_UID_Konstruktionsregeln_Stand_November-2020.pdf) enthält Infos auch für andere Länder
- Mit Beispiel auf [pruefziffernberechnung.de](http://www.pruefziffernberechnung.de/U/USt-IdNr.shtml#PZBE)
- [Steuerbehörde belastingdienst.nl](https://www.belastingdienst.nl/wps/wcm/connect/nl/btw/content/btw-identficatie-omzetbelastingnummer)

