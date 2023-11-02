
## Beispiel Slider

```js
let sliderRot;

function setup() {
  createCanvas(800, 800);
  
  sliderRot = createSlider(0, 255, 100);
  sliderRot.position(10, 60);

  
}

function draw() {
  background(255);

  text("Rotwert", 10, 100);
  let rotwert=sliderRot.value();

  noStroke();
  fill(rotwert, 50, 200, 100);
  ellipse(width/2, height/2, 700, 400);
 
}


```

## Aufgabe
Gestalte zwei Formen, deren Verhalten zueinander durch Slider verändert wird. Beispiel: eine Form wird gross, die andere klein, sie nähern sich oder entfernen sich. Versuche den Eindruck einer Art von Tanz zu kreieren. 

### Inspiration 'Tanz der Formen'
<a href="http://lillian.com/films/" target="_blank">(Lilian F. Schwartz)</a>
