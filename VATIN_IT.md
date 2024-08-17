<!--- ### VATIN_IT --->

### ITALIEN il numero di registrazione IVA 
xxx

#### Abkürzungen
- P.IVA : Partita IVA (IVA = Imposta sul Valore Aggiunto) 
- P.I. 

#### Name und Adresse freigegeben 
JA

#### Beispiele
<!---  
style="font-family:monospace,monospace; color:brown;"| <b style="color:teal">EG</b><span style="color:olive">pp</span> <span style="color:red">bbbb</span><span style="color:orange"> ssss</span> kkkk kkkk kkkk kkkk k

$${\color{red}Red}$$
--->
- <code style="font-family:monospace,monospace; color:brown;"| <b style="color:teal">EG</b><span style="color:olive">pp</span> <span style="color:red">bbbb</span><span style="color:orange"> ssss</span> kkkk kkkk kkkk kkkk k>
- P.I. 01680870670 Confezioni Valentina Srl - All rights reserved - P.Iva $${\color{blue}IT} \space {\color{red}01680870670}$$ 
- IT `00950501007` : gültig "BANCA D'ITALIA" aus https://github.com/digitalfondue/vatchecker
- IT `02866820240` : gültig aus https://www.valbruna-stainless-steel.com/
- IT `12345670017` : gültig geprüft mit VIES, id aus http://sima.cat/nif.php
- IT `00000010215` : valide, aber ungültig (aus BMF_UID_Konstruktionsregeln.pdf bmf.gv.at)
- IT `12345670785` : valide, aber ungültig (aus pruefziffernberechnung.de)
- IT `12345678903` : nicht valide, da y1-3 = 890 (aus icosaedro.it) - ist aber Luhn-valide

#### Länge und Formate

elf, nur Ziffern

    x1-7 darf nicht 000000 sein
    y1-3 = 001-100, 120, 121

11 digits (the first 7 digits is a progressive number, the following 3 means the province of residence, the last digit is a check number 

#### Prüfzeichensystem
- [Luhn's Algorithm](https://en.wikipedia.org/wiki/Luhn_algorithm) nach [(en wikipedia)](https://en.wikipedia.org/wiki/VAT_identification_number)

#### Quellen
- [BMF_UID_Konstruktionsregeln.pdf bmf.gv.at](https://www.bmf.gv.at/dam/jcr:9f9f8d5f-5496-4886-aa4f-81a4e39ba83e/BMF_UID_Konstruktionsregeln.pdf) enthält Infos auch für andere Länder
- Algorithmus und Beispiel auf [pruefziffernberechnung.de](http://www.pruefziffernberechnung.de/U/USt-IdNr.shtml#PZIT) 
- http://www.icosaedro.it/cf-pi/ by Umberto Salsi
