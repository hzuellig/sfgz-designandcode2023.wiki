# Schleifen
## Schleifen und Schleifen: zeitlich und räumlich
`draw()`
Die Funktion `draw()` funktioniert als zeitliche Endlosschleife. Nehmen wir an, wir zeichnen einen Pixel von links nach rechts auf dem Bildschirm. Wir möchten als den horizontalen Pixelwert bei jedem Durchlaufen der Schleife um 1 erhöhen. [Beispiel](https://editor.p5js.org/hzuellig/sketches/9WDhrYypG)
Die Zeit für einen Durchlauf der draw Funktion hängt von verschiedenen Faktoren ab (Prozessor-Geschwindigkeit, Browser, etc..), aber per Standard-Einstellung versucht p5js 60 mal pro Sekunde auf den Canvas zu zeichnen. Wir können die Geschwindigkeit allerdings mit einem Programmierbefehl `frameRate()` selbst einstellen. Innerhalb der Klammern (das Argument) steht die Anzahl der Frames pro Sekunde:<br/>
Dabei zeichnet p5js in jedem Durchlauf bloss einen einzigen Pixel. Dies wird klar, wenn die Funktion `background()` in den `draw()` Loop eingefügt wird. 
Möchtet ihr jedoch eine Form in einem einzigen Frame mehrfach gezeichnet haben, so braucht ihr ein neues Programmierkonzept: Schleifen.

* <a href="https://editor.p5js.org/hzuellig/sketches/aKRnKF780" target="_blank">Zeitliche Wiederholung (Frame by Frame)</a> <br/><br/>

Was aber, wenn man in einem einzigen Frame den ganzen Durchlauf zeichnen möchte? Mit den bisherigen Konzepten ist das recht viel Schreibarbeit!
* <a href="https://editor.p5js.org/hzuellig/sketches/gRSJsFfuG" target="_blank">Wiederholung in einem einzigen Frame</a>

Studiert den Code oben, was ändert sich genau, was bleibt gleich? <br/>
Wir schauen uns nun an, wie wir diesen Code einfacher schreiben könnten. 

## Struktur einer for Schleife
Bevor wir uns diese im Detail anschauen, überlegen wir, welche Angaben wir dazu brauchen. Wenn du zum Beispiel 10 Liegestützen machen musst, so zählst du mit 1,2,3,4,5.... bis 10. Schauen wir uns das genauer an, so sehen wir da drei Angaben. <br/>
1. Angabe: wo beginnst du zu zählen? Theoretisch könntest du auch bei 10 oder 11 beginnen und von dort hochzählen. <br/>
2. Angabe: wann hörst du auf? Wenn du etwas nicht unendlich machen willst, brauchst du einen Schwellenwert. Wenn der überschritten ist, hört du auf.<br/>
3. Angabe: um wieviel erhöhst du bei jedem Schritt? Hier erhöhst du um 1. Theoretisch könntest du auch so zählen: 1,3,5,7.... und dann bei 20 aufhören. <br/>
Mit diesen drei Angaben haben wir nun die Konzepte angesehen, die wir auch für die for Schleife benötigten. <br/>

In Programmiersprache sagt man:<br/>
1. Angabe: wo beginnst du zu zählen? **Initialisierung der Laufvariable**.<br/>
2. Angabe: wann hörst du auf? **Durchlauf-Bedingung** <br/>
3. Angabe: um wieviel erhöhst du bei jedem Schritt? **Laufvariable updaten** <br/>
In Pseudocode:<br/>
`for (init; test; update) {`<br/>
`// Teil der Schleife`<br/>
`}`<br/>
<br/>
[[images/for_schleife_fluss.png]]
<br/>
Mit init deklarieren wir eine neue Variable, die im Schleifenblock for verwendet wird. Normalerweise verwenden wir den Variablennamen i, aber ihr könnt jeden anderen Namen dafür verwenden. Der mittlere Teil test prüft, ob die Variable i einen bestimmten Wert erreicht hat. Der letzte Teil update ändert den Variablenwert bei jedem Durchlauf (d.h. die Variable wird entweder erhöht oder verkleinert). 

Um zu sehen was mit `i` bei jeder Iteration der Schleife passiert, schreibt mal ein `console.log(i)`; in den Schleifenblock.<br/><br/>

Die Kondition die man in den runden Klammern überprüft nennt man auch Durchlauf-Bedingung (relational expression). Es vergleicht zwei Werte (in unserem Fall i und die Grösse der Skizze eq. width) mit einem Vergleichsoperator. In unserem Beispiel haben wir `i < width` verwendet. Der Operator ist kleiner als  (<). Die gebräuchlichsten Operatoren sind dieselben wie bei den Bedingungen:
<br/>
`<` Weniger als<br/>
`<=` Kleiner oder gleich und kleiner als<br/>
`>=` Grösser oder gleich und grösser als<br/>
`>` Grösser als<br/>
`!=` nicht gleich<br/>
Die Durchlauf-Bedingung gibt immer true oder false zurück. Wir können uns bei jedem Durchlauf fragen:<br/>

Ist i mit dem Wert 10 kleiner oder gleich width? Ja….. Schleife weitermachen.<br/>
Ist i mit dem Wert 20 kleiner oder gleich width? Ja….. Schleife weitermachen.<br/>
Ist i mit dem Wert 30 kleiner oder gleich width? Ja….. Schleife weitermachen.<br/>
… 10, 20, 30, 40, 50, 60, 70, 80, etc….. Ja….. Schleife weitermachen.<br/>
Ist i mit dem Wert 400 kleiner oder gleich 400 (width ist auf 400 gesetzt)? Ja….. Schleife weitermachen.<br/>
Ist i mit dem Wert 410 kleiner oder gleich 400? Nein…. Stop<br/>
Solange also die Bedingung wahr ist, wird die Schleife ausgeführt. Sobald die Bedingung falsch wird, wird der Code <br/>innerhalb der Schleifenfunktion nicht mehr ausgeführt und die for-Schleife endet.<br/>


### Uebung 
Mache eine Kopie deines ersten Mandalas, bei dem du pro Frame nur eine Form zeichnest und programmiere eines, das den ganzen Durchlauf in einem Frame aufbaut. 

#### Export SVG
Extended: Exportiere verschiedene Zustände als SVG, folge den Anweisungen im Beispiel unten.
* SVG Export: 
https://editor.p5js.org/hzuellig/sketches/ewlNSsa3c


## Übungssequenzen zu zweit -- Code lesen lernen, Improvisation, Variation
* Lasst euch von ChatGPT eine Mandala Variante kreieren: lest euren Code ein und fragt um eine abgeänderte Version
* Lest den generierten Code Schritt für Schritt. Wenn ihr etwas nicht versteht, fragt nach Erklärungen, lest in der Referenz nach. Arbeitet so lange, bis ihr den Code so gut versteht, dass ihr wieder eine eigene Version daraus generieren könnt
* Veröffentlicht eure Versionen hier https://editor.p5js.org/ (Login über Slack mitgeteilt)
* Nehmt eine Version einer anderen Gruppe und macht daraus nochmals eine Variante
* Wählt aus, welches ist die beste eurer Versionen, diskutiert warum?
