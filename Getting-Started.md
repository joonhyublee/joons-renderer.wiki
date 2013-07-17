**[Home](https://github.com/joonhyublee/joons-renderer/wiki) > 
Getting Started**

## Installation - Processing IDE
Coming soon.  

## Installation - Manual
1. [Download][1] the library & unzip.
1. Copy & paste **'joonsrenderer'** folder to Processing's **'libraries'** folder, located in Documents/Processing/ for Windows.

[1]: https://github.com/joonhyublee/joons-renderer/wiki/Download

## Basic Example
1. Copy and paste the code below to a new Processing sketch.  
1. Run and press **'R'** to start rendering. The console will display the render progress.
1. Check your sketch folder. It should contain the original and rendered PNG image files.

_Left: Before, Right: After render._  
![Before](https://lh3.googleusercontent.com/-9dIoLmyoXaA/Uca_rJxfWGI/AAAAAAAACnE/ACVNU_heHUg/w400-h300-no/captured.png)
![After](https://lh3.googleusercontent.com/-HYIzTDxz2Rs/Uca_sGrX7OI/AAAAAAAACnM/wXTVoFpZZtU/w400-h300-no/rendered.png)

```java
import joons.JoonsRenderer;

JoonsRenderer jr;

//Camera Setting.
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
  jr.beginRecord(); //Make sure to include things you want rendered.

  camera(eyeX, eyeY, eyeZ, centerX, centerY, centerZ, upX, upY, upZ);
  perspective(fov, aspect, zNear, zFar);

  jr.background("cornell_box", 100, 100, 100); //Cornell Box: width, height, depth.
  jr.background("gi_instant"); //Global illumination.

  translate(0,10,-10);
  rotateY(-PI/8);
  rotateX(-PI/8);
  jr.fill("diffuse", 255, 255, 255);
  box(20);

  jr.endRecord(); //Make sure to end record.
  jr.displayRendered(true); //Display rendered image if render is completed, and the argument is true.
}

void keyPressed() {
  if (key == 'r' || key == 'R') jr.render(); //Press 'r' key to start rendering.
}
```