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
## Zweite Übung
Gestalte eine 'Pinsel', der sich je nach Position anders verhaltet, grösser, kleiner, transparenter, farbiger wird. 

## Ein Bild als Pinsel verwenden
* <a href="https://editor.p5js.org/hzuellig/sketches/D77TIH5r3" target="_blank">Bildimport</a>
* <a href="https://editor.p5js.org/hzuellig/sketches/gIeA8_qZy" target="_blank">Beispiel</a> 

# Bildimport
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
  //Referenz zu copy https://p5js.org/reference/#/p5.Image/copy 
  // was bedeuten die 9 Parameter?
  copy(img, mouseX, mouseY, 100, 20, mouseX+10,mouseY+20, 100, 20);
  
}

```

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

# Uebung 
Erweitere deinen Mauspinsel, benutze ein Bild und exportiere drei ausgewählte Zeichnungen mit der obigen Funktion.

