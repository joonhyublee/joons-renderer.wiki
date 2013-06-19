**joons-renderer** brings Sunflow's ray-tracing to Processing.
* Installation & getting your first render.
* Detailed tutorial with examples.
* List of supported and unsupported functionalities.
* Example sketches.

## Example
![Example](https://lh5.googleusercontent.com/-q5MHc8nmGZ4/UcG1pU1fuzI/AAAAAAAACmg/AgsVujT-zcU/w1000-h375-no/Sample.png)
(1) Original Processing sketch, (2) Rendered using **joons-renderer**.

  * Find works of other people using **joons-renderer** on [Tumblr](http://www.tumblr.com/tagged/joonsrenderer), [Flickr](http://www.flickr.com/search/?q=joons%20renderer), [YouTube](http://www.youtube.com/results?search_query=joonsrenderer), and [Vimeo](http://vimeo.com/search?q=joonsrenderer).
  * For animated examples, check out [depth-of-field enabled](http://www.youtube.com/watch?v=g9GZM1pmrl4) and [disabled](http://www.youtube.com/watch?v=06qPq-v1zZI).

## Features
Code as usual in [Processing](http://processing.org), and make small additions to your code to make it look realistic. **joons-renderer** reads geometry from Processing, puts it through [Sunflow](http://sunflow.sourceforge.net/index.php?pg=gall) ray-tracer engine, and returns the exact same view, rendered. It supports:
* Texture
* Light
* Depth-of-field

.. and more. Using it can be as simple as:

    fill("mirror");
    sphere(15);