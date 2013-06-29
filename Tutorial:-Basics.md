* [Basic Example](#Basic Example)
* [Create Renderer](#Create Renderer)
* [Camera Setting](#Camera Setting)
* [Stuff to be Rendered](#Stuff to be Rendered)
* [Render](#Render)
* [Display Rendered Result](#Display Rendered Result)

<a name="Basic Example"/>
## Basic Example
_Before_  
![Basic example before](https://lh3.googleusercontent.com/-9dIoLmyoXaA/Uca_rJxfWGI/AAAAAAAACnE/ACVNU_heHUg/w800-h600-no/captured.png)

_After_  
![Basic exmaple after](https://lh3.googleusercontent.com/-HYIzTDxz2Rs/Uca_sGrX7OI/AAAAAAAACnM/wXTVoFpZZtU/w800-h600-no/rendered.png)
```java
import joons.JoonsRenderer;

JoonsRenderer jr;

//camera declarations
float eyeX = 0;
float eyeY = 0;
float eyeZ = 120;
float centerX = 0;
float centerY = 0;
float centerZ = -1;
float upX = 0;
float upY = 1;
float upZ = 0;
float fov = PI / 4; 
float aspect = 4/3f;  
float zNear = 5;
float zFar = 10000;

void setup() {
  size(800, 600, P3D);
  jr = new JoonsRenderer(this);
}

void draw() {
  jr.beginRecord(); //Make sure to include methods you want rendered.

  camera(eyeX, eyeY, eyeZ, centerX, centerY, centerZ, upX, upY, upZ);
  perspective(fov, aspect, zNear, zFar);

  jr.cornellBox(100, 100, 100); //cornellBox(width, height, depth);
  jr.background("gi_instant"); //Global illumination.

  translate(0,10,-10);
  rotateY(-PI/8);
  rotateX(-PI/8);
  jr.fill("diffuse", 255, 255, 255);
  box(20);

  jr.endRecord(); //Make sure to end record.
  jr.displayRendered(true); //Display rendered image if rendering is completed, and the argument is true.
}

void keyPressed() {
  if (key=='r' || key=='R') jr.render(); //Press 'r' key to start rendering.
}
```
<a name="Create Renderer"/>
## Create Renderer
This declaration should be outside `setup()` and `draw()`, so that it can be referenced from anywhere.
```java
JoonsRenderer jr;
```
Construct as below. Make sure to use **P3D** mode for Processing.
```java
void setup() {
  size(800, 600, P3D);
  jr = new JoonsRenderer(this);
}
```
You may also use image setting methods here. Actually you can use them anywhere (e.g. inside `draw()` to dynamically change parameters). Parameters are collected just before the actual render anyway. But keep them in `setup()` to organize things.
```java
  jr = new JoonsRenderer(this);
  jr.setSizeMultiplier(1);
  jr.setSampler("bucket");
  jr.setAA(-2,0);
  jr.setCaustics(1);
```
Find out more about **[Image Setting](https://github.com/joonhyublee/joons-renderer/wiki/Tutorial:-Image-Setting)**.
<a name="Camera Setting"/>
## Camera Setting
```java
float eyeX = 0;
float eyeY = 0;
float eyeZ = 120;
float centerX = 0;
float centerY = 0;
float centerZ = -1;
float upX = 0;
float upY = 1;
float upZ = 0;
float fov = PI / 4; 
float aspect = 4/3f;  
float zNear = 5;
float zFar = 10000;
```
These are a numbers needed for:
```java
  camera(eyeX, eyeY, eyeZ, centerX, centerY, centerZ, upX, upY, upZ);
  perspective(fov, aspect, zNear, zFar);
```
which are the stock Processing methods for [perspective](http://processing.org/reference/perspective_.html) and [camera](http://processing.org/reference/camera_.html). Use them anywhere, in any order.  
**joons-renderer** will duplicate the sketch as displayed by Processing.
<a name="Stuff to be Rendered"/>
## Stuff to be Rendered
**joons-renderer** will only render geometry in between `jr.beginRecord()` and `jr.endRecord()` inside `draw()`.
```java
  jr.beginRecord(); //Make sure to include methods you want rendered.

  camera(eyeX, eyeY, eyeZ, centerX, centerY, centerZ, upX, upY, upZ);
  perspective(fov, aspect, zNear, zFar);

  jr.cornellBox(100, 100, 100); //cornellBox(width, height, depth);
  jr.background("gi_instant"); //Global illumination.

  translate(0,10,-10);
  rotateY(-PI/8);
  rotateX(-PI/8);
  jr.fill("diffuse", 255, 255, 255);
  box(20);

  jr.endRecord(); //Make sure to end record.
```
Use Processing's 3D methods like `box()`, `sphere()`, and etc. as usual, but use `jr.background()`, `jr.fill()`, `jr.cornellBox()` and etc. that set rendering properties in reference to the `jr` renderer you created.
<a name="Render"/>
## Render
Simply use:
```java
jr.render();
```
The `draw()` loop that comes right after this method is called is rendered.
<a name="Display Rendered Result"/>
## Display Rendered Result
Use `jr.displayRendered(boolean displaySwitch)` at the end of `draw()`:
```java
jr.displayRendered(true);
```
This displays the rendered result if render was completed at least once, and if **displaySwitch** is set **true**.