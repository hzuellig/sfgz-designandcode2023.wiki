# Transformationen
### Rotate

Drehen geschieht in p5js indem ich nicht ein einzelnes Objekt, sondern das ganze Koordinatensystem drehe. Zuerst tönt das kompliziert, aber es hat Vorteile. Man kann so ganze Formationen gemeinsam drehen.Standardmässig passiert die Rotation des Koordinatensystems um den Nullpunkt links oben. Das bedeutet aber, dass das Objekt aus dem sichtbaren Bereich gedreht wird!
[[images/rotationN.png]]<br/>
[Beispiel](https://editor.p5js.org/hzuellig/sketches/66-AR__gD)
<br/>
Standardmässig erwartet p5js die Winkelangaben im Bogenmass (Radians). Die Winkelangaben sind entsprechend anzugeben, ein voller Kreis entspricht 2π. [Detailerklärungen](https://at.bettermarks.com/mathe-portal/mathebuch/winkel-im-bogenmass.html). Um mit Grad zu arbeiten, könnt den Modus entweder umstellen:<br/>

`angleMode(DEGREES);`<br/>
Oder ihr lässt euch die Gradangaben mit der Funktion radians in Radians umrechnen:<br/>

`let angabenInRadians=radians(angabenInGrad);`<br/>

###  Translate
Wenn ich hingegen ein Objekt um sein Zentrum drehen möchte, muss ich zuerst den Nullpunkt des Koordinatensystems verschieben. Das macht man mit dem Befehl `translate(x,y);`<br/>
[[images/translateN.png]]<br/>
###  Übung
> Um wieviele Pixel müsst ihr das Koordinatensystem schieben, damit das Rechteck sich um sein Zentrum dreht?<br/>
> [Vorlage](https://editor.p5js.org/hzuellig/sketches/d6AISSJuI)

###  push, pop

Wenn ich das Koordinatensystem verschoben und gedreht habe, dann bleibt es so. Alle weiteren Formen werden verschoben und gedreht gezeichnet. Manchmal möchte man aber etwas drehen und dann etwas darüber zeichnen, das nicht gedreht ist. Dann speicherst du zuerst die alte Position des Koordinatensystems ab. Das machst du mit der Funktion `push();` Dann machst du deine Transformationen und zeichnest die Objekte. Um das Koordinatensystem wieder zurück auf die alte Position zu bringen, rufst du den Befehl `pop();` auf. Alle Schritte im Überblick in diesem Beispiel: <br/> 
[Beispiel](https://editor.p5js.org/hzuellig/sketches/sGR3lj3o_)

## Bewegung und Rotation
Die bisherigen Beispiele zeigten eine statische Rotation. Wenn du nun den Rotationswinkel in jedem Frame laufend erhöhst, dann entsteht der Eindruck von Bewegung. Das folgende Beispiel zeigt das.
###  Übung
> Betrachte diesen [Sketch zur Rotation](https://editor.p5js.org/hzuellig/sketches/kYj5kA-IN) und mache dir eine Kopie. Deine Aufgabe ist nun, das Quadrat ebenfalls rotieren zu lassen. Visuell wird das dann so wie unten aussehen. Tipp: Quadrat erst zeichnen, nachdem die Transformation und Rotation erfolgt ist.<br/>
> [[images/rotation_uebg.png \| height=400px]]<br/>

## Dynamische Rotation über Variablen
* <a href="https://editor.p5js.org/hzuellig/sketches/vr0AinkuA" target="_blank">Beispiel Step 1  (Bsp. Editor)</a>
* <a href="https://github.com/hzuellig/weltformat2023/wiki/Variablen" target="_blank">Das Konzept von Variablen</a>
* <a href="https://editor.p5js.org/hzuellig/sketches/fOboPVVMs" target="_blank">Beispiel Step 2 (Steuerung über Klick)  (Bsp. Editor)</a>
* <a href="https://editor.p5js.org/hzuellig/sketches/3kj70qvJy" target="_blank">Beispiel Step 3 (automatisches Hochzählen)  (Bsp. Editor)</a>

## Aufgabe
Gestalte ein Mandala über Rotation von Formen. Stelle dir selber Herausforderungen: was wäre, wenn zwei Formen in unterschiedliche Richtungen drehen, was, wenn etwas grösser und kleiner wird, etc.? 
Extended: Exportiere verschiedene Zustände als SVG, folge den Anweisungen im Beispiel unten.
* SVG Export: 
https://editor.p5js.org/hzuellig/sketches/ewlNSsa3c

### Inspiration Mandalas, Flowers
<img src="images/Mandala.png" width="400"><br/>

<img src="images/EmmaKunz.jpg" ><br/>
Bildnachweis Website Emma Kunz, https://www.emma-kunz.com/de/museum

<img src="images/Mandala-Asia.jpeg" width="300"><br/>
Bildnachweis: https://karmandala.de/blog/mandala-bedeutung-und-geschichte


## Übungssequenzen zu zweit -- Code lesen lernen, Improvisation, Variation
* Lasst euch von ChatGPT eine Mandala Variante kreieren: lest euren Code ein und fragt um eine abgeänderte Version
* Lest den generierten Code Schritt für Schritt. Wenn ihr etwas nicht versteht, fragt nach Erklärungen, lest in der Referenz nach. Arbeitet so lange, bis ihr den Code so gut versteht, dass ihr wieder eine eigene Version daraus generieren könnt
* Veröffentlicht eure Versionen hier https://editor.p5js.org/ (Login über Slack mitgeteilt)
* Nehmt eine Version einer anderen Gruppe und macht daraus nochmals eine Variante
* Wählt aus, welches ist die beste eurer Versionen, diskutiert warum?

***
## Interaktion
Du hast bereits die Interaktion über die Maus und über Slider kennengelernt. Das Mikrofon des Gerätes bietet eine weitere Möglichkeit. 
* <a href="https://editor.p5js.org/hzuellig/sketches/gKDZvnxju" target="_blank">Über Audio Input</a>
* <a href="https://p5js.org/examples/sound-mic-input.html" target="_blank">p5.js Sound Library, Beispiel Input Mikrofon </a>


## 1. Hauptaufgabe
Entwickle dein Mandala weiter: 
Integriere Schritt für Schritt bisher Gelerntes wie Interaktion, Slider. Spiele mit Bewegungsverlauf, Variablen. Überlege, wie du den Sound in die Visualisierung integrieren kannst. Stell dir deine eigene Aufgabe, such dir Inspirationen, zum Beispiel unter den Stichworten Mandala, Flowers, VJing. Stelle ein Moodboard zusammen, studiere und analysiere die visuellen Muster. 
 <br/>
https://digital-nature.netlify.app/
<br/>

Abgabe 16.11. 18:00 <br/>
https://github.com/hzuellig/sfgz-designandcode2023/tree/main/reposStudierende <br/>
Haupt Folder mit deinem Namen erstellen <br/>
Beschriftung: Nachname_Vorname (ohne Sonderzeichen), d.h. z.Bsp. Ebnoether_Lukas <br/>
Folder für Aufgabe 1, Beschriftung Aufgabe_1

## Daniel Shiffmann erklärt Transformationen
https://www.youtube.com/watch?v=o9sgjuh-CBM&t=11s

# Extended
## Block 3 Fun with Sinus, Cosinus and Noise
<img src="images/flower.png" width="400"><br/>
* <a href="https://setosa.io/ev/sine-and-cosine/" target="_blank">Sinus und Cosinus visuell dargestellt</a>
* <a href="https://en.wikipedia.org/wiki/Perlin_noise" target="_blank">Perlin Noise</a>
* <a href="https://p5js.org/reference/#/p5/noise" target="_blank">p5 Referenz zu Noise</a>
* <a href="https://editor.p5js.org/hzuellig/sketches/nvBcAd5i2" target="_blank">Spirale Step 1  (Bsp. Editor)</a>
* <a href="https://editor.p5js.org/hzuellig/sketches/-5r9ybbUQ" target="_blank">Spirale Step 2  (Bsp. Editor)</a>
* <a href="https://editor.p5js.org/hzuellig/sketches/Rl4aDC_wQ" target="_blank">Flower End  (Bsp. Editor)</a>