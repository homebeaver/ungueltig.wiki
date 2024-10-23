<!--- ### VATIN_NL --->

### BTW-identificatienummer 
Die VATIN btw-identificatie (BTW-id) hat den gleichen Aufbau wie die OB-Nummer, nur mit NL Präfix. Die OB-Nummer besteht aus der [Bürgerservicenummer](https://www.belastingdienst.nl/wps/wcm/connect/de/privatpersonen/inhalt/was-ist-die-buergerservicenummer). Diese ist eine Nummer für alle, die etwas mit den niederländischen Behörden zu tun haben. 

Besonderheiten:
- die Prüfziffer ist nicht am Ende, sondern vor dem B
- die letzten drei Zeichen spielen für die Prüfzifferberchnung keine Rolle 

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

#### Länge und Formate

zwölf Zeichen, neun Ziffern, die Neunte ist Prüfziffer, die letzen drei Zeichen `B` und eine Subnummer spielen für die Validierung keine Rolle.

Uw ob-nummer ziet er zo uit:

- 9 cijfers. Bent u zzp'er, dan zijn dit de 9 cijfers van uw burgerservicenummer (bsn)
- de letter B
- 2 cijfers, ook wel 'subnummer' genoemd

#### Prüfzeichensystem

Die verwendete Variante des [[MOD 11 Verfahrens|MOD 11#i]] mit $${ G_i = i }$$ ist kein [ISO 7064 Sicherheitsverfahren](https://de.wikipedia.org/wiki/ISO/IEC_7064). Die Prüfziffer X wird nicht vergeben.

#### Quellen

- [BMF_UID_Konstruktionsregeln.pdf bmf.gv.at](https://www.bmf.gv.at/dam/jcr:9f9f8d5f-5496-4886-aa4f-81a4e39ba83e/BMF_UID_Konstruktionsregeln.pdf) enthält Infos auch für andere Länder
- Mit Beispiel auf [pruefziffernberechnung.de](http://www.pruefziffernberechnung.de/U/USt-IdNr.shtml#PZBE)
- [Steuerbehörde belastingdienst.nl](https://www.belastingdienst.nl/wps/wcm/connect/nl/btw/content/btw-identficatie-omzetbelastingnummer)

