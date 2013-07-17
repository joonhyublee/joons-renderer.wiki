<a name="top"/>
**[Home](https://github.com/joonhyublee/joons-renderer/wiki) > 
[Tutorial](https://github.com/joonhyublee/joons-renderer/wiki/Tutorial) > 
Tutorial: Fill**

* [Light](#Light)
* [Constant](#Constant)
* [Diffuse](#Diffuse)
* [Shiny](#Shiny)
* [Mirror](#Mirror)
* [Glass](#Glass)
* [Phong](#Phong)
* [Ambient Occlusion](#Ambient Occlusion)

<a name="Light"/>
## Light
* `jr.fill("light", float radiance R, G, B)`
* `jr.fill("light", float radiance R, G, B, int samples)`

**[^ top](#top)**

<a name="Constant"/>
## Constant
* `jr.fill("constant", float R, G, B)`

**[^ top](#top)**

<a name="Diffuse"/>
## Diffuse
* `jr.fill("diffuse", float R, G, B)`

**[^ top](#top)**

<a name="Shiny"/>
## Shiny
* `jr.fill("shiny", float R, G, B)`
* `jr.fill("shiny", float R, G, B, float shininess)`

**[^ top](#top)**

<a name="Mirror"/>
## Mirror
* `jr.fill("mirror", float R, G, B)`

**[^ top](#top)**

<a name="Glass"/>
## Glass
* `jr.fill("glass", float R, G, B)`
* `jr.fill("glass", float R, G, B, float indexOfRefraction)`
* `jr.fill("glass", float R, G, B, float indexOfRefraction, float absorptionDistance, float apsorption R, G, B)`

**[^ top](#top)**

<a name="Phong"/>
## Phong
* `jr.fill("phong", float diffuse R, G, B)`
* `jr.fill("phong", float diffuse R, G, B, float specular R, G, B)`
* `jr.fill("phong", float diffuse R, G, B, float specular R, G, B, float specularityHardness, float reflectionBluriness)`

**[^ top](#top)**

<a name="Ambient Occlusion"/>
## Ambient Occlusion
* `jr.fill("ambient_occlusion", float bright R, G, B)`
* `jr.fill("ambient_occlusion", float bright R, G, B, dark R, G, B, float maxDistance, int samples)`

**[^ top](#top)**