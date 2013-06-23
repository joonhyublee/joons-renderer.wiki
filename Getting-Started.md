### Installation - Processing IDE
Coming soon.  

### Installation - Manual
[Download][1] the library, unzip it, take the _'joonsrenderer'_ folder inside it, and copy it to your Processing's _'libraries'_ folder (located at Documents/Processing/).

[1]: https://github.com/joonhyublee/joons-renderer/wiki/Download

### Basic Example
1. Copy and paste the code below to a new Processing sketch.  
1. Run and press _'R'_ to start rendering. The console displays render progress.
1. Check out your sketch folder, as it now contains the original and rendered image files.

Before render  
![Before](https://lh3.googleusercontent.com/-9dIoLmyoXaA/Uca_rJxfWGI/AAAAAAAACnE/ACVNU_heHUg/w800-h600-no/captured.png)

After render  
![After](https://lh3.googleusercontent.com/-HYIzTDxz2Rs/Uca_sGrX7OI/AAAAAAAACnM/wXTVoFpZZtU/w800-h600-no/rendered.png)

Code  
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
  jr.displayRendered(true); //Display rendered image if rendering completed, and the argument is true.
}

void keyPressed() {
  if (key=='r' || key=='R') jr.render(); //Press 'r' key to start rendering.
}
```