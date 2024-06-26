<!--- ### VATIN_NL --->

### xxx

Besonderheiten:
- die Prüfziffer ist nicht am Ende, sondern vor dem B


#### Abkürzungen

- BTW : belasting toegevoegde waarde
- OB-Nummer : omzetbelastingnummer

#### Freigabe 
- Konstruktionsregeln : JA
- Name und Adresse : JA

#### Beispiele

- NL `010000446B01` : valide, aber ungültig 
- NL `003660564B01` : gültig STAM + DE KONING BOUW B.V. EINDHOVEN
- NL `111234567B01` : valide 

#### Länge und Formate

zwölf Zeichen 

Uw ob-nummer ziet er zo uit:

- 9 cijfers. Bent u zzp'er, dan zijn dit de 9 cijfers van uw burgerservicenummer (bsn)
- de letter B
- 2 cijfers, ook wel 'subnummer' genoemd

#### Prüfzeichensystem

Die verwendete Variante des MOD 11 Verfahrens ist kein [ISO 7064 Sicherheitsverfahren](https://de.wikipedia.org/wiki/ISO/IEC_7064).

#### Quellen

- [BMF_UID_Konstruktionsregeln.pdf bmf.gv.at](https://www.bmf.gv.at/dam/jcr:9f9f8d5f-5496-4886-aa4f-81a4e39ba83e/BMF_UID_Konstruktionsregeln.pdf) enthält Infos auch für andere Länder
- Das Beispiel auf [pruefziffernberechnung.de](http://www.pruefziffernberechnung.de/U/USt-IdNr.shtml#PZBE) basiert auf dem "alten" neunstelligen Format, ist aber korrekt und der Algorithmus funktioniert auch mit dem zehnstelligen Format
- https://www.belastingdienst.nl/wps/wcm/connect/nl/btw/content/btw-identficatie-omzetbelastingnummer

