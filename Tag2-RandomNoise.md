# Randomness

```js
function setup() {
  createCanvas(400, 400);
}

function draw() {
  background(250);
  noStroke();
  fill(0);
  a = random(-20, 20);
  b = random(-20, 20);
  circle(200 + a, 200 + b, 350);
  fill(255);
  //circle(200, 200, 350);
}


```
Beispiel: https://editor.p5js.org/hzuellig/sketches/rCbhy2W4f


# Noise
Vieles in der Natur ist nicht einer strengen Regelmässigkeit unterworfen, aber die Unterschiede sind auch nicht rein zufällig. Beachtet zum Beispiel die Farben eines Herbstbaumes. Versucht man, mit der random Funktion, Farben zwischen rot und grün zu erzeugen, so ergibt sich kein natürlicher Effekt.  <br/>
Ein Algorithmus namens Perlin Noise, der von Ken Perlin entwickelt wurde, berücksichtigt einen natürlicheren Zufallsgenerator. Sein Algorithmus erzeugt eine ausgeglichenere Sequenz an Zufallszahlen. [Referenz zu Noise](https://p5js.org/reference/#/p5/noise)<br/>
[Weiterführende Info auf Wikipedia](https://en.wikipedia.org/wiki/Perlin_noise#:~:text=Perlin%20noise%20is%20a%20procedural,details%20are%20the%20same%20size.)<br/>
Das obige Beispiel mit Noise: 
[Beispiel zu Noise](https://editor.p5js.org/hzuellig/sketches/kuEvT2jK6)<br/>
Die Skizze unten illustriert, welche Funktion der Wert hat, mit dem man die Parameter erhöht. Im zweiten Beispiel auf der Referenz ist das `let noiseScale=0.02;`<br/> Generell gilt, je höher der Wert ist, desto unregelmässiger wird der Noise. Darstellung: https://genekogan.com/code/p5js-perlin-noise/ <br/>
[[images/Noise.jpg]]<br/>
* <a href="https://p5js.org/reference/#/p5/noise" target="_blank">p5 Referenz zu Noise</a>

# Extended
## Block 3 Fun with Sinus, Cosinus and Noise
<img src="images/flower.png" width="400"><br/>
* <a href="https://setosa.io/ev/sine-and-cosine/" target="_blank">Sinus und Cosinus visuell dargestellt</a>
* <a href="https://en.wikipedia.org/wiki/Perlin_noise" target="_blank">Perlin Noise</a>
* <a href="https://editor.p5js.org/hzuellig/sketches/nvBcAd5i2" target="_blank">Spirale Step 1  (Bsp. Editor)</a>
* <a href="https://editor.p5js.org/hzuellig/sketches/-5r9ybbUQ" target="_blank">Spirale Step 2  (Bsp. Editor)</a>
* <a href="https://editor.p5js.org/hzuellig/sketches/Rl4aDC_wQ" target="_blank">Flower End  (Bsp. Editor)</a>