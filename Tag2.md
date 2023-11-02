# Transformationen in p5.js

Transformationen (wie Verschiebung, Rotation, Skalierung, etc.) werden in p5.js nicht auf Objektebene, sondern auf Ebene des Koordinatensystems ausgeführt. Was zuerst kompliziert tönt, ist in der Praxis viel einfacher.  Man kann so ganze Formationen gemeinsam drehen, skalieren, verschieben, ohne sich um die Geometrie des einzelnen Objekts kümmern zu müssen.

## Beispiel Rotation
Standardmässig passiert die Rotation des Koordinatensystems um den Nullpunkt links oben. <br/>

<img src="images/rotationN.png" width="500"><br/>
```js
rect(20,20,20,30);//graues Rechteck
rotate(radians(30));//Rotation Koordinatensystem
rect(20,20,20,30);//rotes Rechteck 
```
p5.js erwartet die Angaben zur Rotation im sogenannten Bogenmass (2PI entsprechen 360 Grad). Zum Umrechnen von Grad in Bogenmasse gibt es die Funktion `radians(30)`.

[Ein Beispiel](https://editor.p5js.org/hzuellig/sketches/66-AR__gD)



## Beispiel Verschieben 
<img src="images/translateN.png" width="300"><br/>
```js
rect(20,20,20,30);//graues Rechteck
translate(20,20);//Verschiebung Koordinatensystem
rect(20,20,20,30);//rotes Rechteck 
```


## Verschieben und Rotation kombiniert

<img src="images/translte-rotate.png" width="700"><br/>

```js
rectMode(CENTER);//zeichnet Rechteck von der Mitte her
translate(50,50);
rotate(radians(30));//Rotation Koordinatensystem
rect(0,0,20,30);//rotes Rechteck Mitte auf Koordinaten 0 des verschobenen und rotierten Systems
```

## Skalieren
* <a href="https://editor.p5js.org/belleville/sketches/w55KjyyCf" target="_blank">Function scale</a>
* <a href="https://editor.p5js.org/belleville/full/ixc9HV_J8" target="_blank">Typo-Ornament"</a>

## Aufbau Rotation
* <a href="https://editor.p5js.org/hzuellig/sketches/vr0AinkuA" target="_blank">Beispiel Step 1  (Bsp. Editor)</a>
* <a href="https://github.com/hzuellig/weltformat2023/wiki/Variablen" target="_blank">Das Konzept von Variablen</a>
* <a href="https://editor.p5js.org/hzuellig/sketches/fOboPVVMs" target="_blank">Beispiel Step 2 (Steuerung über Klick)  (Bsp. Editor)</a>
* <a href="https://editor.p5js.org/hzuellig/sketches/3kj70qvJy" target="_blank">Beispiel Step 3 (automatisches Hochzählen)  (Bsp. Editor)</a>

* SVG Export: 
https://editor.p5js.org/hzuellig/sketches/ewlNSsa3c

## Aufgabe
Gestalte ein Mandala über Rotation von Formen. Stelle dir selber Herausforderungen: was wäre, wenn zwei Formen in unterschiedliche Richtungen drehen, was, wenn etwas grösser und kleiner wird, etc.? 
Extended: Exportiere verschiedene Zustände als SVG, folge den Anweisungen im Beispiel oben.

### Inspiration Mandalas, Flowers
<img src="images/Mandala.png" width="400"><br/>
* <a href="https://www.google.com/search?client=firefox-b-d&sca_esv=571523402&sxsrf=AM9HkKlp0D-Q2sgPnz1ahIh4yfnrGuZAnA:1696668433511&q=Emma+Kunz&tbm=isch&source=lnms&sa=X&ved=2ahUKEwi-tJ-6xuOBAxUyxAIHHZ_vCyIQ0pQJegQIDRAB&biw=1716&bih=928&dpr=2" target="_blank">Emma Kunz</a>
* <a href="https://www.google.com/search?client=firefox-b-d&sca_esv=571523402&sxsrf=AM9HkKmLFl7sLmFk1KAAsF5nZHJPqgFMHg:1696668976241&q=joy+division+album+cover">Joy Division</a>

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

## Daniel Shiffmann erklärt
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