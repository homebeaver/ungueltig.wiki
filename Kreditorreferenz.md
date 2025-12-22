<!--- ### Kreditorreferenz --->

### Kreditorreferenz ISO-11649
(RF Creditor Reference, Structured Creditor Reference, SCOR oder SCOR-Referenz), siehe [Wikipedia](https://de.wikipedia.org/wiki/Strukturierte_Kreditorreferenz).


#### Abkürzungen
- SCOR

#### Aufbau

Die Kreditorreferenz ist eine bis zu 25-stellige Zeichenfolge, die mit `RF` und zwei Prüfziffern beginnt. 

Damit ist der Aufbau und die Berechnung der Prüfziffern identisch zur [[IBAN]], allerdings gibt es keine Land mit [[alpha-2 Code|Ländercode#alpha-2]] `RF`. Der zweite Unterschied sind die explizit erlaubten Kleinbuchstaben, die aber keinen Bedeutungsunterschied ausmachen.

#### Beispiele
- `RF45abc` : 
ist gleichbedeutend mit
- `RF45ABC`
- `RF18539007547034` : ist gleichbedeutend mit
- `RF18000000000539007547034` : maximale Länge 
- `RF18 5390 0754 7034` : bessere Lesbarkeit, im Anhang A der Norm


#### Prüfzeichensystem
Das verwendete [[MOD 97-10]] Verfahren ist ein [ISO 7064 Sicherheitsverfahren](https://de.wikipedia.org/wiki/ISO/IEC_7064).

#### Quellen
- https://cdn.standards.iteh.ai/samples/50649/a769e57fc5a34724bac3a5d18a2b8407/ISO-11649-2009.pdf
