<a name="top"/>
**[Home](https://github.com/joonhyublee/joons-renderer/wiki) > 
[Tutorial](https://github.com/joonhyublee/joons-renderer/wiki/Tutorial) > 
Tutorial: Background**

## Background Color
* `jr.background(float gray)`
* `jr.background(float r, g, b)`

## Global Illumination - Instant
* `jr.background("gi_instant")`
* `jr.background("gi_instant", int samples, int sets, float c, float biasSamples)`

## Global Illumination - Ambient Occlusion
* `jr.background("gi_ambient_occlusion")`
* `jr.background("gi_ambient_occlusion", float bright r, g, b, dark r, g, b, float maxDist, int samples)`

## Cornell Box
* `jr.background("cornell_box", float width, height, depth)`
* `jr.background("cornell_box", float width, height, depth, radiance R, G, B, int samples)`
* 
```java
jr.background("cornell_box", float width, height, depth, radiance R, G, B, int samples, left R, G, B, right R, G, B, back R, G, B, top R, G, B, bottom R, G, B)
```