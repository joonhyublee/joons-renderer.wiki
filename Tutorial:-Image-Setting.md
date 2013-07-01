* [Image Size](#Image Size)
* [Sampler](#Sampler)
* [Anti-Aliasing](#Anti-Aliasing)
* [Caustics](#Caustics)
* [Trace Depth](#Trace Depth)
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
## Image Size
* `jr.setSizeMultiplier(int multiplier);`

Sets output image size as a multiple of the sketch size. This determines the size of the rendered PNG file in your sketch folder.  
**multiplier** can be **.. 0.1, 0.5, 1, 2 ..** and so on.

<a name="Sampler"/>
## Sampler
* `jr.setSampler(String sampler);`

Sets the **sampler** for rendering to either **"ipr"** or **"bucket"**. Default is **"bucket"**.  
With **"ipr"**, you get crisp & pixelated image. Use **"bucket"** for anti-aliasing and depth of field.

_Left: **"ipr"**, Right: **"bucket"**._  
![](https://lh5.googleusercontent.com/-DXhVsd1qi1w/Uccxuvq9TcI/AAAAAAAACss/7j92w13IWmk/w400-h300-no/Sampler1.png)
![](https://lh3.googleusercontent.com/-Wr-uV7VBQUc/UccxuwkOBjI/AAAAAAAACsw/ilj2iAQiqqs/w400-h300-no/sampler2.png)

<a name="Anti-Aliasing"/>
## Anti-Aliasing
* `jr.setAA(int minAA, int maxAA);`  
* `jr.setAA(int minAA, int maxAA, int AASamples);`

Sets the extent of anti-aliasing (AA).  AA is effective only with **"bucket" sampler.**  
**minAA** and **maxAA** can be **.. -2, -1, 0, 1, 2 ..** and so on, and **maxAA** must be equal to or greater than **minAA**.  
**minAA** applies to featureless parts (e.g. area), and **maxAA** applies to feature parts of image (e.g. edge).  
I recommend **(-2, 0)** for rough and **(0, 2)** for high-quality rendering. Higher quality will take more time.

_Left: **(-2, 0)**, Right: **(0, 2)**._  
![](https://lh6.googleusercontent.com/-jzkzU4Rwb30/Uccab08HcEI/AAAAAAAACqk/dkSHBqyPoBA/w400-h300-no/AA1.png)
![](https://lh5.googleusercontent.com/-vNdDg4dDMH8/Uccab444JGI/AAAAAAAACqo/6wZWZrgp0GQ/w400-h300-no/AA2.png)

**AASamples** determines quality of blur when depth of field (DOF) is enabled. It can be **1, 2, 3, 4 ..** and so on.  
If you're not using DOF, which is disabled by default, set it to **1** or just don't set it.

_From left to right, **minAA = 0, maxAA = 2, AASamples = 1, 2, 4, 8.**_  
![](https://lh5.googleusercontent.com/-PKmFXfVZivY/Uccg9ppVsyI/AAAAAAAACrU/DM2z5n4Y6mA/w400-h300-no/AA3.png)
![](https://lh3.googleusercontent.com/-TTMYoFH71hc/Uccg9dOMMiI/AAAAAAAACrM/7FpLggJMIBc/w400-h300-no/AA3-2.png)
![](https://lh6.googleusercontent.com/-PPwS8zi_bZE/Uccg9nG0xAI/AAAAAAAACrE/Gsr7VjFrLtE/w400-h300-no/AA4.png)
![](https://lh3.googleusercontent.com/-PRyX46Fs-Ms/Uccg-LWduJI/AAAAAAAACrY/zaqCZL2IelQ/w400-h300-no/AA5.png)

<a name="Caustics"/>
## Caustics
* `jr.setCaustics(int emitInMillions)`
* `jr.setCaustics(int emitInMillions, int gather, float radius)`

Caustics determine the quality of reflected and refracted light projected onto surfaces.  
**emitInMillions** is the number of photons used to render caustic in millions, and can be **1, 2, .. ,10, 30, 100.** and so on.


**gather** determines the way photons are gathered, processed and rendered. Low **gather** sometimes causes black burning.  
Appropriate **gather** is around **100 + 10 * (emitInMillions - 5)**. This calculation is used as default, but try bigger **gather** if the burning problem persists.  
**radius** is the radius within which photons are gathered. **0.5** usually does the job.



<a name="Trace Depth"/>
## Trace Depth

<a name="Depth of Field"/>
## Depth of Field (DOF)
* `jr.setDOF(float focusDepth, float lensRadius);`

Without this, everything is focused by default. Use **"bucket" sampler** for `setSampler()`. You may use `setDOF()` inside `draw()` to dynamically change DOF. Use `setAA()` to control **AASamples**, which determines render quality.

**focusDepth** is focal distance from the camera.  
Bigger the **lensRadius**, which can be **.. 0.1, 0.5, 1, 2, 5, 10 ..** and so on, blurrier the image.  

_Left: **lensRadius** of **5**, Right: **10**._  
![](https://lh6.googleusercontent.com/-2JL_fHU-B_o/UccnZWY7lAI/AAAAAAAACsM/CU8w66HlyjU/w400-h300-no/DOF1.png)
![](https://lh5.googleusercontent.com/-qMO5VOTtKLU/UccnZnxdlVI/AAAAAAAACsQ/BoroRlbiRU8/w400-h300-no/DOF2.png)