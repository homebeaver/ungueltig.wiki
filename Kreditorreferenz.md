<!--- ### Kreditorreferenz --->

### Kreditorreferenz ISO-11649
(RF Creditor Reference, Structured Creditor Reference, SCOR oder SCOR-Referenz), siehe [Wikipedia](https://de.wikipedia.org/wiki/Strukturierte_Kreditorreferenz).


#### Abkürzungen
- SCOR

#### Aufbau

Die Kreditorreferenz ist bis zu 25-stellige Zeichenfolge, die mit `RF` und zwei Prüfziffern beginnt. 

Damit ist der Aufbau identisch zur IBAN, allerdings gibt es keine Land mit [[alpha-2 Code|Ländercode#alpha-2]] RF.

Creditor Reference looks like IBAN for RF, which is not a country code
https://github.com/homebeaver/ungueltig/issues/3
Gebräuchlich sind die folgenden Schreibweisen:
#### Beispiele
- `RF45abc` : 
ist gleichbedeutend mit
- `RF45ABC`
- `RF18539007547034` : ist gleichbedeutend mit
- `RF18000000000539007547034` : maximale Länge 
- `RF18 5390 0754 7034` : bessere Lesbarkeit (nicht normiert)


#### Prüfzeichensystem
Das verwendete [[Luhn]] Verfahren ist ein [ISO 7064 Sicherheitsverfahren](https://de.wikipedia.org/wiki/ISO/IEC_7064).

#### Quellen
- https://cdn.standards.iteh.ai/samples/50649/a769e57fc5a34724bac3a5d18a2b8407/ISO-11649-2009.pdf
