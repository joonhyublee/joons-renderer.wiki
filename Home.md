## Example
![Example](https://lh5.googleusercontent.com/-q5MHc8nmGZ4/UcG1pU1fuzI/AAAAAAAACmg/AgsVujT-zcU/w1000-h375-no/Sample.png)

(1) The original _Processing_ sketch, (2) Glossy texture rendered using *_joons-renderer library_*, (3) Mirrory texture.

  * Find works of other people using joons-renderer library on [http://www.flickr.com/search/?q=joons%20renderer Flickr], [http://www.tumblr.com/tagged/joonsrenderer Tumblr],  [http://www.youtube.com/results?search_query=joonsrenderer YouTube], and [http://vimeo.com/search?q=joonsrenderer Vimeo].
  * For animated examples, [http://www.youtube.com/watch?v=g9GZM1pmrl4 depth-of-field enabled] and [http://www.youtube.com/watch?v=06qPq-v1zZI disabled].

## Features
  * Code as you normally would in _[http://processing.org Processing]_, just *_ray-trace the result_* with _[http://sunflow.sourceforge.net/index.php?pg=gall Sunflow]_ renderer.
  * The library reads what's on Processing's output, and returns the exact same view,  *_rendered_*.
  * It supports:
    * Textures
    * Light sources
    * Depth-of-field
    * External file objects
    * .. and others

=Updates=
My library brings _[http://sunflow.sourceforge.net/index.php?pg=gall Sunflow]'s_ photo-realistic rendering capability to _[http://processing.org Processing]_. I wrote it for personal use, but thought I'd share. I'm no programming expert, and I expect many errors. If something doesn't work, *_please write to me on the "Issues" page_* so that I can fix it ASAP.

Oh, and many thanks to [http://martinpblogformasswritingproject.blogspot.com/ monkstone] who kept up with the library throughout the past few years during which I was unable to maintain it for personal reasons. His contributions are very much appreciated. I think I'll look into the codes he [https://github.com/monkstone/joons-fork forked] and refer to them in updating the library in the future. (Sorry, I don't know how to work with github). You can find out about his experiments with the library at: [http://martinpblogformasswritingproject.blogspot.kr/2012/10/joons-sunflow-renderer-fork.html 1], [http://martinpblogformasswritingproject.blogspot.kr/2012/10/the-sunflow-coordinate-system.html 2], [http://martinpblogformasswritingproject.blogspot.kr/2012/10/moer-experiments-with-my-joons-fork.html 3], [http://martinpblogformasswritingproject.blogspot.kr/2012/10/another-matrix-test-for-joons-fork.html 4], [http://martinpblogformasswritingproject.blogspot.kr/2012/10/nested-matrix-test-joons-fork-render.html 5], [http://martinpblogformasswritingproject.blogspot.kr/2012/10/improved-joons-fork-arcball-added.html 6].

_Changes_
  * *_v0.71_* Updated library to be compatible with Processing 2.0b9, thanks to [http://martinpblogformasswritingproject.blogspot.com/ monkstone] _(Jun 2, 2013)_.
  * *_v0.70_* Implemented box(width, height, depth), pushMatrix() and popMatrix(), thanks to [http://www.flickr.com/photos/p1r/ P1r] and archieboytom _(Nov 2, 2010)_.
  * *_v0.69_* Implemented beginShape(QUAD_STRIP), thanks to koeberle _(Oct 11,2010)_.
  * *_v0.68_* Fixed the incompatibility issue on Mac and Linux, thanks to [http://www.sojamo.de andreas schlegel], [http://martinpblogformasswritingproject.blogspot.com/ monkstone] and davephillips _(Oct 8,2010)_.

_To-do's_
  * Add ready-to-render examples to the library zip.
  * Update the rendering engine to Sunflow v0.07.3.
  * Enable multi-thread rendering.