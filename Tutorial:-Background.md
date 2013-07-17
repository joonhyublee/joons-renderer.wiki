<a name="top"/>
**[Home](https://github.com/joonhyublee/joons-renderer/wiki) > 
[Tutorial](https://github.com/joonhyublee/joons-renderer/wiki/Tutorial) > 
Tutorial: Background**

* [Background Color](#Background Color)
* [Global Illumination - Instant](#Global Illumination - Instant)
* [Global Illumination - Ambient Occlusion](#Global Illumination - Ambient Occlusion)
* [Cornell Box](#Cornell Box)

<a name="Background Color"/>
## Background Color
* `jr.background(float gray)`
* `jr.background(float r, g, b)`

<a name="Global Illumination - Instant"/>
## Global Illumination - Instant
* `jr.background("gi_instant")`
* `jr.background("gi_instant", int samples, int sets, float c, float biasSamples)`

<a name="Global Illumination - Ambient Occlusion"/>
## Global Illumination - Ambient Occlusion
* `jr.background("gi_ambient_occlusion")`
* `jr.background("gi_ambient_occlusion", float bright r, g, b, dark r, g, b, float maxDist, int samples)`

<a name="Cornell Box"/>
## Cornell Box
* `jr.background("cornell_box", float width, height, depth)`
* `jr.background("cornell_box", float width, height, depth, radiance R, G, B, int samples)`
* `jr.background("cornell_box", float width, height, depth, radiance R, G, B, int samples, left R, G, B,`
`right R, G, B, back R, G, B, top R, G, B, bottom R, G, B)`

3  
3  
3  
3  
3  
3  
3  
3  
3  
3  
3  
3  
3  
3  
3  
3  
3  
3  
3  
3  
3  
3  
3  
3  
3  
3  