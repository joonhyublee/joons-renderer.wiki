## Image Setting
```java
import joons.JoonsRenderer;
JoonsRenderer jr;

void setup() {
  size(800, 600, P3D);
  jr = new JoonsRenderer(this);
  jr.setSizeMultiplier(1);
  jr.setAA(-2, 0);
}
```
### Image Size
`jr.setSizeMultiplier(int multiplier);`  
Set output image size as a multiple of sketch size. This determines the size of the rendered PNG file in your sketch folder.  
**multiplier** can be **.. 0.1, 0.5, 1, 2 ..** and so on.
### Anti-Aliasing
`jr.setAA(int minAA, int maxAA);`  
`jr.setAA(int minAA, int maxAA, int AASamples);`  
Set the extent of anti-aliasing.  
**minAA** and **maxAA** can be **.. -2, -1, 0, 1, 2 ..** and so on, and **maxAA** must be greater than **minAA**.  
**minAA** level applies to featureless parts of image, e.g. an area, and **maxAA** level applies to feature parts of image, e.g. an edge.  
I recommend **(-2, 0)** for rough and **(0, 2)** for high-quality renderings. Higher quality will take more time.
