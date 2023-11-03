# Transformationen
### Rotate

Drehen geschieht in p5js indem ich nicht ein einzelnes Objekt, sondern das ganze Koordinatensystem drehe. Zuerst tönt das kompliziert, aber es hat Vorteile. Man kann so ganze Formationen gemeinsam drehen.Standardmässig passiert die Rotation des Koordinatensystems um den Nullpunkt links oben. Das bedeutet aber, dass das Objekt aus dem sichtbaren Bereich gedreht wird!
[[images/rotationN.png\| width=400px]]<br/>
[Beispiel](https://editor.p5js.org/hzuellig/sketches/66-AR__gD)
<br/>
Standardmässig erwartet p5js die Winkelangaben im Bogenmass (Radians). Die Winkelangaben sind entsprechend anzugeben, ein voller Kreis entspricht 2π. [Detailerklärungen](https://at.bettermarks.com/mathe-portal/mathebuch/winkel-im-bogenmass.html). Um mit Grad zu arbeiten, könnt den Modus entweder umstellen:<br/>

`angleMode(DEGREES);`<br/>
Oder ihr lässt euch die Gradangaben mit der Funktion radians in Radians umrechnen:<br/>

`let angabenInRadians=radians(angabenInGrad);`<br/>

###  Translate
Wenn ich hingegen ein Objekt um sein Zentrum drehen möchte, muss ich zuerst den Nullpunkt des Koordinatensystems verschieben. Das macht man mit dem Befehl `translate(x,y);`<br/>
[[images/translateN.png \| width=400px]]<br/>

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
Exportiere verschiedene Zustände als png.

### Inspiration Mandalas, Flowers
<img src="images/Mandala.png" width="400"><br/>

<img src="images/EmmaKunz.jpg" ><br/>
Bildnachweis Website Emma Kunz, https://www.emma-kunz.com/de/museum

<img src="images/Mandala-Asia.jpeg" width="300"><br/>
Bildnachweis: https://karmandala.de/blog/mandala-bedeutung-und-geschichte



***
