<!--- ## TIN --->

## TAX identification number (TIN)

### EU
Es gibt keine einheitliche Besteuerung von Privatpersonen in Europa. Jedes Land benennt die TIN anders, hat ein eigenes Format dieser Nummer, ein anders Prüfzifferverfahren. In vielen Ländern dient die Steuernummer als Kennzeichen für Personen (PID) und ist in amtlichen Dokumenten wie Personalausweisen, Pässen oder Führerscheinen aufgeführt. Personenkennzeichen ändern sich zeitlebens nicht. In ihnen sind oft Geburtsdatum und Geschlecht kodiert. Manchmal auch eine Region (der Geburt oder des Ausstellungsortes). Im [[Codice Fiscale|TIN_IT]] sind Geschlecht, Geburtsdatum und -region und sogar der Name kodiert. 

#### Region
In einigen Personenkennzeichen oder TINs werden Regionen kodiert, was sich manchmal als überholt herausstellt. Beispiel: die [[österreichische TIN|TIN_AT]] beginnt mit zwei Ziffern, der Finanzamtsnummer wo die TIN vergeben wurde (`46` für Linz). Seit 2021 werden diese Ziffern nicht mehr so vergeben, denn die Finanzämter wurden in einer Reform zentralisiert.

#### Kodierung des Geschlechts
Um platzsparend das Geschlecht zu kodierten, wird in vielen Länder-PIDs eine Ziffer $${\color{orange}g}$$ bestimmt, aus der das Geschlecht abgeleitet werden kann. Gerade Ziffern stehen für weiblich. Auch diese Regelung wird in einigen Ländern als nicht mehr zeitgemäß betrachtet.

#### Geburtsdatum
Nicht einheitliche Kodierung (in [[TIN_HU]] als $${\color{orange}DDDDD}$$), manchmal $${\color{orange}JJMMTT}$$, manchmal $${\color{orange}TTMMJJ}$$, ohne Jahrhundert. Das Jahrhundert wird in einer Ziffer $${\color{orange}c}$$ kodiert. Die Ziffer kann der Monat sein, z.B. [[TIN_BG]] oder in [[Polen|TIN_PL]], wo bei Geburten vor 1900 zum Monat 80 addiert wird: `999231` bedeutet 31.Dez.1899. Es gibt Fälle, bei denen das genaue Geburtsdatum nicht bekannt ist - dann wird `00` oder `01` als Tag oder `0000`, `0101` als Monat und Tag kodiert. Diese Praxis hat dazu geführt, dass in Gegenden mit starkem Migrantenzuzug passende Nummern am Monatsanfang ausgehen.

#### Geburtenzähler
Um die Steuernummer eindeutig zu machen, werden vielfach sogenannte Geburtenzähler verwendet für Personen, die am selben Tag geboren sind. Eine gebräuchliche Praxis ist, für Frauen gerade Zahlen, für Männer ungerade zu nutzen.

#### PIDs ändern sich zeitlebens nicht
Diese Aussage ist ein Wunsch. Denn in [[Schweden|TIN_SE]] ändert sich die TIN sobald man Hundert wird. Das Jahrhundert wird mit $${\color{red}-}$$ kodiert, bei Hundertjährigen ändert es sich zu $${\color{orange}+}$$. In Lettland kann jeder seine TIN ändern lassen.

### Tabelle TINs in der EU
Die folgende Tabelle verschafft einen Überblick.
<!-- $${\color{black}U}$$ : Konstanter Wert <br>
  -- wird nicht verwendet -->
$${\color{grey}0123 \space ABC}$$ : Ziffern oder Buchstaben <br>
$${\color{red}01 \space ab}$$ : eingeschränkter Zeichenvorrat <br>
$${\color{orange}901231}$$ : speziell z.B. Datum 90-12-31 <br>
$${\color{orange}g}$$ : Kodierung des Geschlechts, <br>
$${\color{orange}c}$$ : Kodierung des Jahrhunderts, <br>
$${\color{grey}x}$$ : Kodierung des Jahrhunderts und Geschlechts <br>
$${\color{blue}p \space P}$$ : Prüfziffer numerisch, alpha <br>

Details | Bezeichnung (kurz) | Format | [Prüfzeichensystem](https://de.wikipedia.org/wiki/ISO/IEC_7064)
------- | ------------------ | ------ | ---
[[TIN_AT]]| Steuer-Id-Nummer <br> (Abgabenkontonummer) | $${\color{grey}35\color{grey}-123\color{grey}/\color{grey}456 \color{blue}p}$$ | [[LUHN]]
[[TIN_BE]]<br>(PID)| Numéro National (NN) | $${\color{orange}90.12.31 \color{grey}-999. \color{blue}pp}$$ | [[andere-Moduli#mod-97]]
[[TIN_BG]]<br>(PID)| einheitliche Zivilnummer ЕГН | $${\color{orange}901231 \color{grey}99 \color{orange}g \color{blue}p}$$ | [[MOD-11#andere]]
[[TIN_CY]]| Tax Identification Code (TIC) | $${\color{red}0 \color{grey}234567 \color{blue}P}$$ | [[MOD-26_CY]]
[[TIN_CZ]]<br>(PID)| Identifikační číslo osoby IČO | $${\color{orange}90g231 \color{grey}/999 \color{blue}p}$$ | [[MOD-11#andere]]
[[TIN_DE]]| persönliche Steuer-IdNr | $${\color{red}1 \color{grey}234567890 \color{blue}p}$$ | [[MOD-11,10]]
[[TIN_DK]]<br>(PID)| CPR-nummer | $${\color{orange}311290 \color{grey}-c99g}$$ | [[MOD-11#234567]]
[[TIN_EE]]<br>(PID)| isikukood IK | $${\color{grey}x \color{orange}901231 \color{grey}999 \color{blue}p}$$ | [[MOD-11#i]]
[[TIN_ES]]<br>(PID)| número de identificación fiscal NIF | $${\color{orange}X \color{grey}1234567 \color{blue}P}$$ | [[LUHN]] + MOD 23
[[TIN_FI]]<br>(PID)| henkilötunnus (HETU) | $${\color{orange}901231 \color{grey}c999 \color{blue}p}$$ | [[andere-Moduli#mod-31]]
[[TIN_GR]]| Arithmos Forologikou Mitroou AFM | $${\color{grey}12345678 \color{blue}p}$$ | [[MOD 11-2]] Variante
[[TIN_FR]]| numéro d’identification fiscale (NIF) | $${\color{red}3 \color{grey}234567890 \color{blue}ppp}$$ | [[MOD-511]]
[[TIN_HR]]<br>(PID)| Osobni identifikacijski broj (OIB) | $${\color{red}1 \color{grey}234567890 \color{blue}p}$$ | [[MOD-11,10]]
[[TIN_HU]]| adóazonosító jel | $${\color{black}8 \color{orange}23456 \color{grey}999 \color{blue}p}$$ | [[MOD-11#ileft]]
[[TIN_IE]]| Personal Public Service Number (PPS) | $${\color{grey}1234567 \color{blue}P}$$ <br> $${\color{grey}1234567 \color{blue}P \color{red}A}$$| [[MOD-23]]
[[TIN_IT]]| Codice fiscale | $${\color{grey}SSSNNN \color{orange}90Ag8 \color{grey}Z999 \color{blue}P}$$ | [[andere-Moduli#modulus-26]]
[[TIN_LT]]<br>(PID)| asmens kodas | $${\color{grey}x \color{orange}901231 \color{grey}999 \color{blue}p}$$ | [[MOD-11#i]]
[[TIN_LU]]| Tax Identification Number | $${\color{orange}19901231 \color{grey}999 \color{blue}pp}$$ | [[LUHN]] + Verhoeff
[[TIN_LV]]<br>(PID)| personas kods | $${\color{orange}3 \color{grey}2 \color{orange}1290 \color{grey}c99g \color{blue}p}$$ | [[MOD-11#andere]]
[[TIN_MT]]| |  | todo
[[TIN_NL]]<br>(PID)| Burgerservicenummer (BSN) | $${\color{grey}12345678 \color{blue}p}$$ | [[MOD-11#i]]
[[TIN_PL]]<br>(PID)| Numer PESEL | $${\color{orange}90c231 \color{grey}999g \color{blue}p}$$ | [[MOD-10#9731]]
[[TIN_PT]]| Número de identificação fiscal (NIF) | $${\color{grey}12345678 \color{blue}p}$$ | [[MOD-11#i]]
[[TIN_RO]]<br>(PID)| Codul de înregistrare fiscală (CIF) | $${\color{grey}x \color{orange}901231 \color{red}zz \color{grey}999 \color{blue}p}$$ | [[MOD-11#andere]]
[[TIN_SE]]<br>(PID)| personnummer | $${\color{orange}901231 \color{red}- \color{grey}99g \color{blue}p}$$ <br> $${\color{orange}901231 \color{red}+ \color{grey}99g \color{blue}p}$$ | [[LUHN]]
[[TIN_SI]]| davčna številka | $${\color{grey}12345678 \color{blue}p}$$ | [[MOD-11#i]]
[[TIN_SK]]| Daňové identifikačné číslo (DIČ) | $${\color{red}1 \color{grey}234567890}$$ | [[MOD 11#wert]]

### Quellen
Im [EU-Prüfmodul für TINs](https://ec.europa.eu/taxation_customs/tin/#/check-tin) werden TIN-Nummern auf deren Gültigkeit geprüft, allerdings nur wenn das EU-Land einen Algorithmus freigibt. TIN-Nummern für juristische Personen werden nicht validiert (_the TIN online check module can validate only the structure of TIN referring to a natural person_).

- https://ec.europa.eu/taxation_customs/tin/#/tin-country

### Nicht EU Länder
- [[NORWEGEN fødselsnummer|TIN_NO]]
- [[ISLAND kennitala|TIN_IS]]
- [[BRASILIEN Cadastro de Pessoas Físicas (CPF)|CPF]]
- [[CHILE Rol Único Nacional|TIN_CL]]