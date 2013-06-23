### joons-renderer brings Sunflow's ray-tracing to Processing.
* **[Download](https://github.com/joonhyublee/joons-renderer/wiki/Download)**
* **[Getting Started](https://github.com/joonhyublee/joons-renderer/wiki/Getting-Started)**
* **[Tutorial] (https://github.com/joonhyublee/joons-renderer/wiki/Tutorial)**
* **[Supported & Unsupported Functions](https://github.com/joonhyublee/joons-renderer/wiki/Supported%20&%20Unsupported%20Functions)**
* **[Example Sketches](https://github.com/joonhyublee/joons-renderer/wiki/Example-Sketches)**
* Works of others using **joons-renderer** on [Tumblr](http://www.tumblr.com/tagged/joonsrenderer), [Flickr](http://www.flickr.com/search/?q=joons%20renderer), [YouTube](http://www.youtube.com/results?search_query=joonsrenderer), and [Vimeo](http://vimeo.com/search?q=joonsrenderer)
* Animated examples, [depth-of-field enabled](http://www.youtube.com/watch?v=g9GZM1pmrl4) and [disabled](http://www.youtube.com/watch?v=06qPq-v1zZI)

### Features
_Left: Original [Processing](http://processing.org) sketch, Right: Rendered using **joons-renderer**._  
![Example](https://lh4.googleusercontent.com/-2woCXjooM04/UccR69anPII/AAAAAAAACqE/BoXGT_jI-OY/w1600-h600-no/frontpage.png)

Code as usual in [Processing](http://processing.org), and make small additions to render it realistically.  
The code can be as simple as:
```java
fill("shiny", R, G, B);
sphere(15);
```
**joons-renderer** reads geometry from [Processing](http://processing.org), applies [Sunflow](http://sunflow.sourceforge.net/index.php?pg=gall) ray-tracer engine to it,  
and returns the rendered image from the exact same viewpoint. It supports:
* _Texture_
* _Light_
* _Depth-of-field_

.. and more. Check out the [full list of supported & unsupported functions](https://github.com/joonhyublee/joons-renderer/wiki/Supported-&-Unsupported-Functions).

### License
joons-renderer written by Joon Hyub Lee, joonhyub.lee@kaist.ac.kr.  
Use & modify as you want.  
The [source code is available](https://github.com/joonhyublee/joons-renderer) on GitHub.  
Your contribution is highly appreciated!

### Reference
* [Processing](http://processing.org)
* [Processing Reference](http://processing.org/reference/)
* [Processing Source](https://github.com/processing/processing)
* [Sunflow](http://sunflow.sourceforge.net/index.php?pg=gall)
* [Sunflow Wiki](http://sfwiki.geneome.net/index.php5?title=Main_Page)
* [Monkstone's version of Sunflow 0.07.3](https://github.com/monkstone/sunflow)

<script>
  (function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){
  (i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),
  m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)
  })(window,document,'script','//www.google-analytics.com/analytics.js','ga');

  ga('create', 'UA-18368258-3', 'github.com');
  ga('send', 'pageview');
</script>