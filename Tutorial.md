1. **[Image Setting](#Image Setting)**
 1-1. [Image Size](#Image Size)
 1-1. [Sampler](#Sampler)
 1-1. [Anti-Aliasing](#Anti-Aliasing)
 1-1. [Depth of Field](#Depth of Field)

<a name="Image Setting"/>
## Image Setting
* [Image Size](#Image Size)
* [Sampler](#Sampler)
* [Anti-Aliasing](#Anti-Aliasing)
* [Depth of Field](#Depth of Field)

```java
import joons.JoonsRenderer;
JoonsRenderer jr;

void setup() {
  size(800, 600, P3D);
  jr = new JoonsRenderer(this);
  jr.setSizeMultiplier(1);
  jr.setSampler("ipr");
  jr.setAA(-2, 0);
  jr.setDOF(120, 3);
}
```
<a name="Image Size"/>
### Image Size
* `jr.setSizeMultiplier(int multiplier);`

Sets output image size as a multiple of the sketch size. This determines the size of the rendered PNG file in your sketch folder.  
**multiplier** can be **.. 0.1, 0.5, 1, 2 ..** and so on.

<a name="Sampler"/>
### Sampler
* `jr.setSampler(String sampler);`

Sets the sampler for rendering. **"ipr"** or **"bucket"** can be used. Default sampler is **"bucket"**.  
With **"ipr"**, you get crisp & pixelated image, which can be desirable. You need **"bucket"** for anti-aliasing and depth of field.

_Left: **"ipr"**, Right: **"bucket"**._  
![](https://lh5.googleusercontent.com/-DXhVsd1qi1w/Uccxuvq9TcI/AAAAAAAACss/7j92w13IWmk/w400-h300-no/Sampler1.png)
![](https://lh3.googleusercontent.com/-Wr-uV7VBQUc/UccxuwkOBjI/AAAAAAAACsw/ilj2iAQiqqs/w400-h300-no/sampler2.png)

<a name="Anti-Aliasing"/>
### Anti-Aliasing
* `jr.setAA(int minAA, int maxAA);`  
* `jr.setAA(int minAA, int maxAA, int AASamples);`

Sets the extent of anti-aliasing(AA).  AA is effective only with **"bucket"** sampler.  
**minAA** and **maxAA** can be **.. -2, -1, 0, 1, 2 ..** and so on, and **maxAA** must be greater than **minAA**.  
**minAA** level applies to featureless parts of image, e.g. an area, and **maxAA** level applies to feature parts of image, e.g. an edge.  
I recommend **(-2, 0)** for rough and **(0, 2)** for high-quality renderings. Needless to say, higher quality will take more time.

_Left: **(-2, 0)**, Right: **(0, 2)**._  
![](https://lh6.googleusercontent.com/-jzkzU4Rwb30/Uccab08HcEI/AAAAAAAACqk/dkSHBqyPoBA/w400-h300-no/AA1.png)
![](https://lh5.googleusercontent.com/-vNdDg4dDMH8/Uccab444JGI/AAAAAAAACqo/6wZWZrgp0GQ/w400-h300-no/AA2.png)

**AASamples** determines the quality of the out-focusing blur, when depth-of-field(DOF) is enabled. It can be **1, 2, 3, 4 ..** and so on.  
DOF is disabled by default, so use **1** or don't bother setting it, if you're not using DOF.

_From left to right, **minAA = 0, maxAA = 2, AASamples = 1, 2, 4, 8.**_  
![](https://lh5.googleusercontent.com/-PKmFXfVZivY/Uccg9ppVsyI/AAAAAAAACrU/DM2z5n4Y6mA/w400-h300-no/AA3.png)
![](https://lh3.googleusercontent.com/-TTMYoFH71hc/Uccg9dOMMiI/AAAAAAAACrM/7FpLggJMIBc/w400-h300-no/AA3-2.png)
![](https://lh6.googleusercontent.com/-PPwS8zi_bZE/Uccg9nG0xAI/AAAAAAAACrE/Gsr7VjFrLtE/w400-h300-no/AA4.png)
![](https://lh3.googleusercontent.com/-PRyX46Fs-Ms/Uccg-LWduJI/AAAAAAAACrY/zaqCZL2IelQ/w400-h300-no/AA5.png)

<a name="Depth of Field"/>
###Depth of Field
* `jr.setDOF(float focusDepth);`
* `jr.setDOF(float focusDepth, float lensRadius);`
* `jr.setDOF(float focusDepth, float lensRadius, int lensSides, int lensRotation);`

If you don't call this method, a pinhole camera will be used as default, for which everything is focused.  
You can call **setDOF()** in **draw()**, so you can dynamically change your depth of field.  
**focusDepth** is the distance from the camera at which the image will be focused.  
**lensRadius** determines the blurriness, and can be **..0.1, 0.5, 1, 2, 5, 10..** and so on. Bigger the **lensRadius**, blurrier the image.  
**lensSides** determines the shape of the bokeh, and **lensRotation** rotates the bokeh, in **degrees**. Default shape is circle.

_Left: **lensRadius** of **5**, Right: **10**._  
![](https://lh6.googleusercontent.com/-2JL_fHU-B_o/UccnZWY7lAI/AAAAAAAACsM/CU8w66HlyjU/w400-h300-no/DOF1.png)
![](https://lh5.googleusercontent.com/-qMO5VOTtKLU/UccnZnxdlVI/AAAAAAAACsQ/BoroRlbiRU8/w400-h300-no/DOF2.png)