## Image Setting
```java
import joons.JoonsRenderer;
JoonsRenderer jr;
void setup() {
  size(800, 600, P3D);
  jr = new JoonsRenderer(this);
  jr.setSizeMultiplier(1);
  jr.setAA(-2, 0, 1);
}
```
### Image Size
`jr.setSizeMultiplier(int n);`  
Set output image size as a multiple of sketch size. The multiplier can be 0.1, 0.5, 1, 2 and so on.
