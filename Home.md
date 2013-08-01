<a name="top"/>
## joons-renderer brings Sunflow's ray-tracing to Processing.
* **[Download](https://github.com/joonhyublee/joons-renderer/wiki/Download)**
* **[Getting Started](https://github.com/joonhyublee/joons-renderer/wiki/Getting-Started)**
* **[Tutorial] (https://github.com/joonhyublee/joons-renderer/wiki/Tutorial)**
* **[Supported & Unsupported Functions](https://github.com/joonhyublee/joons-renderer/wiki/Supported%20&%20Unsupported%20Functions)**
* **[Example Sketches](https://github.com/joonhyublee/joons-renderer/wiki/Example-Sketches)**
* Works of others using **joons-renderer** on [Tumblr](http://www.tumblr.com/tagged/joonsrenderer), [Flickr](http://www.flickr.com/search/?q=joons%20renderer), [YouTube](http://www.youtube.com/results?search_query=joonsrenderer), and [Vimeo](http://vimeo.com/search?q=joonsrenderer).  
Animated examples, [depth-of-field enabled](http://www.youtube.com/watch?v=g9GZM1pmrl4) and [disabled](http://www.youtube.com/watch?v=06qPq-v1zZI).

## Features
_Left: Original [Processing](http://processing.org) sketch, Right: Rendered using **joons-renderer**._  
![](https://lh6.googleusercontent.com/-WhMal68IAyk/Ucbj_7TrdRI/AAAAAAAACo0/uZAyhRGK7X8/w400-h300-no/captured.png)
![](https://lh4.googleusercontent.com/-xhHVTVq6-1E/UcbkAZ5D5SI/AAAAAAAACo8/LGfbYbo3oZU/w400-h300-no/rendered.png)  
Code as usual in [Processing](http://processing.org), and make small & simple additions to render it realistically:
```java
JoonsRenderer jr;
```
...
```java
jr.fill("glass");
sphere(15);
```
**joons-renderer** reads geometry from [Processing](http://processing.org), applies [Sunflow](http://sunflow.sourceforge.net/index.php?pg=gall) ray-tracer engine to it,  
and returns the rendered image from the exact same viewpoint. It supports:
* _Texture_
* _Light_
* _Depth-of-field_

.. and more. Check out the full list of [supported & unsupported functions](https://github.com/joonhyublee/joons-renderer/wiki/Supported-&-Unsupported-Functions).  
**[^ top](#top)**

## License
joons-renderer written by **Joon Hyub Lee**, joonhyub.lee@kaist.ac.kr.   
Use & modify as you want.  
The [source code is available](https://github.com/joonhyublee/joons-renderer) on GitHub.  
Your contribution is highly appreciated!  
**[^ top](#top)**

## Reference
* [Processing](http://processing.org)
* [Processing Reference](http://processing.org/reference/)
* [Processing Source](https://github.com/processing/processing)
* [Sunflow](http://sunflow.sourceforge.net/index.php?pg=gall)
* [Sunflow Wiki](http://sfwiki.geneome.net/index.php5?title=Main_Page)
* [Monkstone's flavor of Sunflow 0.07.3](https://github.com/monkstone/sunflow)

<script src="http://craezcounter.appspot.com/agxjcmFlemNvdW50ZXJyDwsSB0NvdW50ZXIY6YQBDA/embed.js"></script>

**[^ top](#top)**