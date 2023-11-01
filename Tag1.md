## Rules and Language
* <a href="https://github.com/hzuellig/weltformat2023/wiki/ExamplesCode" target="_blank">Start: 5 Beispiele von Codes</a>

## Überblick, Arbeitsumgebung
* <a href="https://github.com/hzuellig/sfgz-designandcode2023/wiki/Tag1-FirstSteps">Einführung, erste Übung</a>

# Systemvariablen: Mausposition, Mausdrawings
<img src="images/brush.png" width="400"><br/>
* <a href="https://editor.p5js.org/hzuellig/sketches/rA5QYyX33" target="_blank">Mausposition abfragen (Bsp. Editor)</a>
* <a href="https://github.com/hzuellig/weltformat2023/wiki/MouseDrawings" target="_blank">Mouse Drawings</a>

# Mouse Drawings

<img src="images/brush-stroke.jpg" ><br/>
```js

function draw(){

    ellipse(mouseX, mouseY, 20,20);

    //spiegeln an der y-achse
    ellipse(width-mouseX, mouseY, 20,20);
}
```

## Position in ein Stilattribut übersetzen

```js
function setup() {
  createCanvas(510, 510);
  background(255);
}

function draw() {
    /*da die mouseX Position Werte von 0-510 enthalten kann, kann ich sie durch 2 teilen und erhalten Werte von 0-255 -> perfekt für den Farbkanal */
    fill(mouseX/2)
    ellipse(mouseX, mouseY, 10, 10);
}
```

## Ein Bild importieren 
* <a href="https://editor.p5js.org/hzuellig/sketches/D77TIH5r3" target="_blank">Bildimport</a>

# Copy!
https://p5js.org/reference/#/p5.Image/copy

# Ein erstes Beispiel
```js
let img;

function preload() {
  img = loadImage('pfadzudeinembild');
}

function setup() {
  createCanvas(1024, 780);
  image(img, 0, 0);
}

function draw() {

  copy(img, mouseX, mouseY, 100, 20, mouseX+10,mouseY+20, 100, 20);
  
}

```

## Ein Pixel Bild als Pinsel verwenden
* Beispiel: https://editor.p5js.org/hzuellig/sketches/gIeA8_qZy

## Eine Schrift als Pinsel verwenden
* Beispiel: https://editor.p5js.org/hzuellig/sketches/gr4KSLf2Y

## Zersetzen
* https://editor.p5js.org/hzuellig/sketches/58wu8M8pt

## Einen Zustand exportieren 
Bilder über Taste `s` speichern:
```js
function keyReleased() {
    if (key == 's' || key == 'S') {
        let d = new Date();
        let now = d.getFullYear() + "" + (d.getMonth() + 1) + "" + d.getDate() + "" + (d.getHours() + 1) + "-" + (d.getMinutes() + 1) + "" + (d.getSeconds() + 1) + "-" + frameCount;
        saveCanvas(now, 'png');
    }
}
```
## Komposition, Mousedrawing, Copy
<img src="images/brush-2.png" width="400"><img src="images/copycopy.png" width="400">

# Uebung Kreiere deine Regeln!
Gestalte eine Komposition mit Slider aus dem Gelernten. Die Slider steuern, verändern Aspekte deiner Komposition. Baue eine Exportfunktion ein und wähle 3 Bilder aus.

