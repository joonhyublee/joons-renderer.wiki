* [Basic Example](#Basic Example)
* [Fill Example](#Fill Example)
* [Depth of Field Example](#Depth-of-Field Example)
* [Animation Example](#Animation Example)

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
<a name="Fill Example"/>
##Fill Example
_Before_  
![Fill example before](https://lh5.googleusercontent.com/-TZOqvnUHeRA/UcbN8uE7QsI/AAAAAAAACn0/5IN-9FjxD2Q/w800-h600-no/captured.png)

_After_  
![Fill example after](https://lh5.googleusercontent.com/--0HchVqN3Bs/UcbNYVERC1I/AAAAAAAACnk/JucBd7sQFBU/w1600-h1200-no/rendered.png)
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
  jr.setSampler("ipr"); //Rendering mode, either "ipr" or "bucket".
  jr.setSizeMultiplier(2); //Set size of the .PNG file as a multiple of the Processing sketch size.
  jr.setAA(-2, 0, 1); //Set anti-aliasing, (min, max, samples). -2 < min, max < 2, samples = 1,2,3,4..
  jr.setCaustics(10); //Set caustics. 1 ~ 100. affects quality of light scattered through glass.
  //jr.setTraceDepth(2,4,4); //Set trace depth, (diffraction, reflection, refraction). Affects glass. (2,4,4) is good.
  //jr.setDOF(170, 5); //Set depth of field of camera, (focus distance, lens radius). Larger radius => more blurry.
}

void draw() {
  jr.beginRecord(); //Make sure to include methods you want rendered.
  camera(eyeX, eyeY, eyeZ, centerX, centerY, centerZ, upX, upY, upZ);
  perspective(fov, aspect, zNear, zFar);

  jr.background(0, 255, 255); //background(gray), or (r, g, b), like Processing.
  jr.background("gi_instant"); //Global illumination, normal mode.
  //jr.background("gi_ambient_occlusion"); //Global illumination, ambient occlusion mode.

  jr.cornellBox(100, 100, 100); //cornellBox(width, height, depth);

  pushMatrix();
  translate(-40, 20, -20);
  pushMatrix();
  rotateY(-PI/8);

  //jr.fill("light"); or
  //jr.fill("light", r, g, b); or
  //jr.fill("light", r, g, b, int samples);
  jr.fill("light", 5, 5, 5);
  sphere(13);
  translate(27, 0, 0);

  //jr.fill("mirror"); or
  //jr.fill("mirror", r, g, b);    
  jr.fill("mirror", 255, 255, 255);
  sphere(13);
  translate(27, 0, 0);

  //jr.fill("diffuse"); or
  //jr.fill("diffuse", r, g, b);
  jr.fill("diffuse", 150, 255, 255);
  sphere(13);
  translate(27, 0, 0);

  //jr.fill("shiny"); or
  //jr.fill("shiny", r, g, b);  or
  //jr.fill("shiny", r, g, b, shininess);  or
  jr.fill("shiny", 150, 255, 255, 0.1f);
  sphere(13);
  translate(27, 0, 0);
  popMatrix();
  rotateY(PI/8);
  translate(-10, -27, 30);

  //jr.fill("ambient_occlusion"); or
  //jr.fill("ambient_occlusion", bright r, bright g, bright b); or
  //jr.fill("ambient occlusion", bright r, bright g, bright b, dark r, dark g, dark b, maximum distance, int samples);
  jr.fill("ambient_occlusion", 150, 255, 255, 0, 0, 255, 50, 16);
  sphere(13);
  translate(27, 0, 0);

  //jr.fill("phong", r, g, b);
  jr.fill("phong", 150, 255, 255);
  sphere(13);
  translate(27, 0, 0);

  //jr.fill("glass", r, g, b);
  jr.fill("glass", 255, 255, 255);
  sphere(13);
  translate(27, 0, 0);

  //jr.fill("constant", r, g, b);
  jr.fill("constant", 150, 255, 255);
  sphere(13);
  popMatrix();

  jr.endRecord(); //Make sure to end record.
  jr.displayRendered(true); //Display rendered image if rendering is completed, and the argument is true.
}

void keyPressed() {
  if (key=='r' || key=='R') jr.render(); //Press 'r' key to start rendering.
}
```
<a name="Depth of Field Example"/>
## Depth of Field Example
_Before_  
![DOF before](https://lh6.googleusercontent.com/-WhMal68IAyk/Ucbj_7TrdRI/AAAAAAAACo0/uZAyhRGK7X8/w800-h600-no/captured.png)

_After_  
![DOF after](https://lh4.googleusercontent.com/-xhHVTVq6-1E/UcbkAZ5D5SI/AAAAAAAACo8/LGfbYbo3oZU/w800-h600-no/rendered.png)
```java
import joons.JoonsRenderer;

JoonsRenderer jr;
ArrayList<Float> boxes = new ArrayList<Float> ();

//camera declarations
float eyeX = 0;
float eyeY = 120;
float eyeZ = 80;
float centerX = 0;
float centerY = 0;
float centerZ = 10;
float upX = 0;
float upY = 0;
float upZ = -1;
float fov = PI / 4; 
float aspect = 4/3f;  
float zNear = 5;
float zFar = 10000;

void setup() {
  size(800, 600, P3D);
  jr = new JoonsRenderer(this);
  jr.setSampler("bucket");
  jr.setSizeMultiplier(1);
  jr.setAA(0, 2, 4); //setAA(minAA, maxAA, AASamples), increase AASamples to increase blur fidelity.
  jr.setCaustics(20);
  jr.setDOF(130, 3); //setDOF(focusDepth, lensRadius), bigger the lens radius, the blurrier the out-of-focus objects.

  for (int i=0; i<200; i++) {
    boxes.add(random(150)-75);
    boxes.add(random(150)-75);
    boxes.add(random(150)-20);
  }
}

void draw() {
  jr.beginRecord(); //Make sure to include methods you want rendered.

  jr.background(0);
  camera(eyeX, eyeY, eyeZ, centerX, centerY, centerZ, upX, upY, upZ);
  perspective(fov, aspect, zNear, zFar);

  //floor
  jr.fill("diffuse", 100, 100, 100);
  int w=10000;
  beginShape(QUADS);
  vertex(w, -w, 0);
  vertex(-w, -w, 0);
  vertex(-w, w, 0);
  vertex(w, w, 0);
  endShape();

  //lighting
  jr.fill("light", 30, 30, 30, 64);
  int z = 50;
  beginShape(QUADS);
  vertex(-z, -z, 150);
  vertex(-z, z, 150);
  vertex(z, z, 150);
  vertex(z, -z, 150);
  endShape();

  //random boxes
  jr.fill("diffuse", 255, 255, 255);
  for (int i=0; i<boxes.size()/3; i++) {
    translate(boxes.get(i*3), boxes.get(i*3+1), boxes.get(i*3+2));
    box(2);
    translate(-boxes.get(i*3), -boxes.get(i*3+1), -boxes.get(i*3+2));
  }

  translate(-10, 0, 20);
  jr.fill("glass");
  sphere(15);
  translate(20, 0, 0);
  jr.fill("mirror");
  sphere(15);

  endShape();

  jr.endRecord(); //Make sure to end record.
  jr.displayRendered(true); //Display rendered image if rendering is completed, and the argument is true.
}

void keyPressed() {
  if (key=='r' || key=='R') jr.render(); //Press 'r' key to start rendering.
}
```
<a name="Animation Example"/>
## Animation Example
This example produces 120 PNGs, which you can convert into a 4 second (30 fps) movie using Processing's Movie Maker tool (Processing IDE > Tools > Movie Maker, for Processing 2.0 and over).

_Click to go to video._
[![Animation example](https://lh3.googleusercontent.com/-idknOteJ-XM/UccMJz1HZLI/AAAAAAAACpU/hLNwRV_uyPY/w800-h600-no/000.PNG)](http://vimeo.com/68947771)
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

int i = 0;
float r = 35;
String fileName;

void setup() {
  size(800, 600, P3D);
  jr = new JoonsRenderer(this);
}

void draw() {
  jr.render(); //The draw() loop right after this method is called is rendered.
  jr.beginRecord(); //Make sure to include methods you want rendered.

  camera(eyeX, eyeY, eyeZ, centerX, centerY, centerZ, upX, upY, upZ);
  perspective(fov, aspect, zNear, zFar);

  jr.cornellBox(100, 100, 100); //cornellBox(width, height, depth);
  jr.background("gi_ambient_occlusion"); //Global illumination.

  //sun
  translate(0, -15, 0);
  jr.fill("light", 1, 60, 60);
  sphere(5);

  //planet, revolving at +3 degrees per frame.
  translate(r*cos(i*3*2*PI/360f), 0, r*sin(i*3*2*PI/360f));
  jr.fill("mirror");
  sphere(5);

  jr.endRecord(); //Make sure to end record.
  jr.displayRendered(true); //Display rendered image if rendering is completed, and the argument is true.

  if (i < 10) fileName = "00"+i;
  if (i >= 10 && i < 100) fileName = "0"+i;
  if (i >= 100 && i < 1000) fileName = ""+i;
  saveFrame(fileName+".PNG");

  i++;
  if (i == 120) exit();
}
```