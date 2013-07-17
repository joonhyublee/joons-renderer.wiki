<a name="top"/>
**[Home](https://github.com/joonhyublee/joons-renderer/wiki) > 
[Tutorial](https://github.com/joonhyublee/joons-renderer/wiki/Tutorial) > 
Tutorial: Background**

Background code may look like:
```java
import joons.JoonsRenderer;
JoonsRenderer jr;
```
...
```java
void draw() {
  jr.beginRecord();
```
...
```java
  jr.background(150, 150, 200);
  jr.background("cornell_box", 100, 100, 100);
  jr.background("gi_instant");
```
...
```java
  jr.endRecord();
  jr.displayRendered(true);
}
```
## Background Color
* ```jr.background(float gray)```
* ```jr.background(float r, g, b)```

## Global Illumination

## Cornell Box