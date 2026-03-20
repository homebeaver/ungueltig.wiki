<!-- ### CPF-->

### Cadastro de Pessoas Físicas (BRA)

In Brasilien dient die CPF zur Identifikation jedes dort lebenden Bürgers (egal ob brasilianischer Staatsbürger oder nicht) und wird bei den verschiedensten Gelegenheiten (Behörden, Kontoeröffnung, Mietverträge etc.) verlangt. Zusammen mit dem "[Título Eleitoral](https://web.archive.org/web/20250116085442/http://pruefziffernberechnung.de/T/Titulo_Eleitoral.shtml)" ist sie mit Abstand das wichtigste [[Identifikationsmerkmal|Personenkennzeichen]] jedes brasilianischen Staatsangehörigen. Diesbezüglich ist sie mit der Kanadas [[SIN]] und der [[SSN]] der USA vergleichbar, obwohl die CPF keine Versicherungsnummer ist, sondern vom Finanzamt vergeben wird. Gegenwärtig wird in Deutschland die Einführung der entsprechenden [bundesweiten Identifkationsnummer](https://web.archive.org/web/20250116085442/http://pruefziffernberechnung.de/I/Identifikationsnummer.shtml) zur flächendeckenden Überwachung des Bürgers vorbereitet.

#### Aufbau

Struktur | Anzahl Ziffern 
-- | --
$${Z_{11} Z_{10} Z_9 . Z_8 Z_7 Z_6 . Z_5 Z_4 Z_3 - \color{blue} P_2 P_1}$$ | 11

Beispiel `043.033.407-90`, `280.012.389-38`, `123.456.789-09`

Die Ziffer $${Z_3}$$ kennzeichnet die für die Registrierung zuständige Steuerregion.

Berechnung $${ \color{blue} P_2 }$$ :
- $${ G_i = i - 1 }$$
- die Summe ergibt sich aus `0*10 + 4*9 + 3*8 ... = 123`
- `MOD11(123 + 9) = 0`
- $${ \color{blue} P_2 }$$ ist also `9`

Berechnung $${ \color{blue} P_1 }$$ mit $${ G_i = i }$$ auf gleiche Weise : 
- gewichtete Summe ` = 165`
- `MOD11(165 + 0) = 0`
- $${ \color{blue} P_1 }$$ ist also `0`

#### Prüfzeichensystem
Implementierung: [TidBRCheckDigit](https://homebeaver.github.io/standard-validator/apidocs/org/apache/commons/validator/routines/checkdigit/TidBRCheckDigit.html).

Das verwendete [[MOD 11 Verfahren|MOD-11#i]] mit $${ G_i = i }$$ bzw. $${ G_i = i - 1 }$$ ist **kein** [ISO 7064 Sicherheitsverfahren](https://de.wikipedia.org/wiki/ISO/IEC_7064). Es wird für beide Prüfziffern verwendet.

$$
\color{blue}P_i \color{black} =
\begin{cases}
0, \space wenn \space  \color{blue}p_i \color{black} = 10 \\ 
 \color{blue}p_i \color{black} , \space sonst
\end{cases}
$$

#### Bemerkungen
Die Beschreibung in [[pruefziffernberechnung|Quelle#pruefziffernberechnung]] ist nicht korrekt. Auf der brasilianischen Wikipedia Seite ist der Algorithmus anders beschrieben.

<!--
#### Prüfziffer

- Alle Ziffern werden von links nach rechts absteigend mit ihrer Position in der Ziffernfolge gewichtet.
- Die Produkte werden summiert.
- Von der Produktsumme wird die Differenz zum nächst kleineren Vielfachen von 11 bestimmt (modulo 11).
 - Ist das Ergebnis 0 oder 1, so ist die erste Prüfziffer 0.
 - Andernfalls ergibt sich die Prüfzahl nach Subtraktion des Ergbnisses von 11.
- Die ursprüngliche Ziffernfolge wird um die erste Prüfziffer ergänzt.
- Die Schritte 1 - 3 werden entsprechend mit der verlängerten Ziffernfolge für die zweite Prüfziffer wiederholt.

$${ \left( \sum_{i=1}^9 i \cdot Z_i  + \color{blue}p_1 \color{black} \space \right) \space {mod} \space 11 = 0}$$

$${ \left( \sum_{i=1}^9 i \cdot Z_i  + 10 \cdot \color{blue}p_1 \color{black} + \space \color{blue}p_2 \color{black}\space \right) \space {mod} \space 11 = 0}$$

<! --
$${ P_1 = 0, \space wenn \space p_1 = 0 }$$

$${ P_1 = p_1 - 1, \space sonst }$$
-- >

$$
\color{blue}P_i \color{black} =
\begin{cases}
0, \space wenn \space  \color{blue}p_i \color{black} = 0 \\ 
 \color{blue}p_i \color{black} - \space 1, \space sonst
\end{cases}
$$

-->


#### Referenzen
- [http://WWW.Linux.dct.ufms.BR/~fundao/Algoritmos/chtml/CPF.html](https://web.archive.org/web/20250116085442/http://www.linux.dct.ufms.br/~fundao/Algoritmos/chtml/CPF.html)

#### Quelle
- [[pruefziffernberechnung|Quelle#pruefziffernberechnung]]
- https://pt.wikipedia.org/wiki/Cadastro_de_Pessoas_F%C3%ADsicas
- https://web.archive.org/web/20221224003424/http://clubes.obmep.org.br/blog/a-matematica-nos-documentos-cpf/
- https://servicos.receita.fazenda.gov.br/Servicos/CPF/ConsultaSituacao/ConsultaPublica.asp