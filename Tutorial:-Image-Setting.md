<a name="top"/>
**[Home](https://github.com/joonhyublee/joons-renderer/wiki) > 
[Tutorial](https://github.com/joonhyublee/joons-renderer/wiki/Tutorial) > 
Tutorial: Image Setting**

* [Image Size](#Image Size)
* [Sampler](#Sampler)
* [Anti Aliasing](#Anti Aliasing)
* [Caustics](#Caustics)
* [Trace Depths](#Trace Depths)
* [Depth of Field](#Depth of Field)

Image setting code block may look like:
```java
import joons.JoonsRenderer;
JoonsRenderer jr;
```
...
```java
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
* `jr.setSizeMultiplier(int multiplier)`

Sets size of output PNG file as a multiple of sketch size.  
**multiplier** can be **.. 0.1, 0.5, 1, 2 ..** and so on.  
**[^ top](#top)**

<a name="Sampler"/>
## Sampler
* `jr.setSampler(String sampler)`

Sets rendering sampler to either **"ipr"** or **"bucket"**. Default is **"bucket"**.  
Use **"ipr"** for crisp & pixelated image, and **"bucket"** for [anti aliasing](#Anti Aliasing) and [depth of field](#Depth of Field).

_Left: **"ipr"**, Right: **"bucket"**._  
![](https://lh5.googleusercontent.com/-DXhVsd1qi1w/Uccxuvq9TcI/AAAAAAAACss/7j92w13IWmk/w400-h300-no/Sampler1.png)
![](https://lh3.googleusercontent.com/-Wr-uV7VBQUc/UccxuwkOBjI/AAAAAAAACsw/ilj2iAQiqqs/w400-h300-no/sampler2.png)  
**[^ top](#top)**

<a name="Anti Aliasing"/>
## Anti Aliasing
* `jr.setAA(int aaMin, int aaMax)`  
* `jr.setAA(int aaMin, int aaMax, int aaSamples)`

AA is effective only with [**"bucket"** sampler](#Sampler). **aaMin** applies to featureless (e.g. area), and **aaMax** to feature parts of image (e.g. edge).  
**aaMin** and **aaMax** can be **.. -2, -1, 0, 1, 2 ..** and so on, and **aaMax** must be equal to or greater than **aaMin**.  
I recommend **(-2, 0)** for rough and **(0, 2)** for high quality rendering.

_Left: **(-2, 0)**, Right: **(0, 2)**._  
![](https://lh6.googleusercontent.com/-jzkzU4Rwb30/Uccab08HcEI/AAAAAAAACqk/dkSHBqyPoBA/w400-h300-no/AA1.png)
![](https://lh5.googleusercontent.com/-vNdDg4dDMH8/Uccab444JGI/AAAAAAAACqo/6wZWZrgp0GQ/w400-h300-no/AA2.png)

**aaSamples** determines quality of blur when [depth of field](#Depth of Field) is enabled. It can be **1, 2, 3, 4 ..** and so on. It is **1** by default.

_From left to right, **aaSamples** of **1, 2, 4, 8.**_  
![](https://lh5.googleusercontent.com/-PKmFXfVZivY/Uccg9ppVsyI/AAAAAAAACrU/DM2z5n4Y6mA/w400-h300-no/AA3.png)
![](https://lh3.googleusercontent.com/-TTMYoFH71hc/Uccg9dOMMiI/AAAAAAAACrM/7FpLggJMIBc/w400-h300-no/AA3-2.png)
![](https://lh6.googleusercontent.com/-PPwS8zi_bZE/Uccg9nG0xAI/AAAAAAAACrE/Gsr7VjFrLtE/w400-h300-no/AA4.png)
![](https://lh3.googleusercontent.com/-PRyX46Fs-Ms/Uccg-LWduJI/AAAAAAAACrY/zaqCZL2IelQ/w400-h300-no/AA5.png)  
**[^ top](#top)**

<a name="Caustics"/>
## Caustics
* `jr.setCaustics(int emitInMillions)`
* `jr.setCaustics(int emitInMillions, int gather)`
* `jr.setCaustics(int emitInMillions, int gather, float radius)`

Caustics determine quality of reflected and refracted light projected onto surfaces.  
**emitInMillions** is number of photons used in millions, and can be **.. 1, 2, 10, 30 ..** and so on.

_Left: **emitInMillions** of **1**, Right: **10**._  
![](https://lh3.googleusercontent.com/-kpYs1E5mrJo/UeYPVcwlHdI/AAAAAAAAC6g/SMX_vLAkc7I/w400-h300-no/emit1.png)
![](https://lh4.googleusercontent.com/-S6pCGATk5Ik/UeYPVU5askI/AAAAAAAAC6k/j7rbGeBM3EY/w400-h300-no/emit10.png)

**gather** is number of photons gathered for rendering. Low **gather** sometimes causes burning.  
It should be around **50 + 10 * emitInMillions**, but try bigger if burning persists.

_Left: insufficient, Right: sufficient **gather**._  
![](https://lh6.googleusercontent.com/-1QCL4ZZ8Qvs/UeYPVXbi5PI/AAAAAAAAC6o/LHqq2xKN_mM/w400-h300-no/low+gather.png)
![](https://lh3.googleusercontent.com/-bSj2bz-y9MI/UeYPV7VRAAI/AAAAAAAAC6w/h-tNpCkwJ2Q/w400-h300-no/sufficient+gather.png)

**radius** determines size of arbitrary spheres from which photons are gathered. It is **0.5** by default.  
Learn more about [caustics.](http://sfwiki.geneome.net/index.php5?title=Shaders#Caustics)  
**[^ top](#top)**

<a name="Trace Depths"/>
## Trace Depths
* `jr.setTraceDepths(int diff, int refl, int refr)`

Sets number of diffusive, reflective and refractive bounces of light. By default: **diff** is **2**; **refl** is **4**; and **refr** is **4**.  
Learn more about [trace depths.](http://sfwiki.geneome.net/index.php5?title=Shaders#Trace_Depths)  
**[^ top](#top)**

<a name="Depth of Field"/>
## Depth of Field
* `jr.setDOF(float focalDistance, float lensRadius)`

Without depth of field enabled, everything is focused by default.  
Use [**"bucket"** sampler](#Sampler), and change [**aaSamples**](#Anti Aliasing) to control render quality. **focalDistance** is measured from camera.  
Bigger the **lensRadius**, which can be **.. 0.1, 0.5, 1, 2, 5, 10 ..** and so on, blurrier the image.  

_Left: **lensRadius** of **5**, Right: **10**._  
![](https://lh6.googleusercontent.com/-2JL_fHU-B_o/UccnZWY7lAI/AAAAAAAACsM/CU8w66HlyjU/w400-h300-no/DOF1.png)
![](https://lh5.googleusercontent.com/-qMO5VOTtKLU/UccnZnxdlVI/AAAAAAAACsQ/BoroRlbiRU8/w400-h300-no/DOF2.png)  
**[^ top](#top)**