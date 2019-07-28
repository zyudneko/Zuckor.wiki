`BCGE.Sprite()` is a constructor. Sprites are the main objects in BCGE. They have a position and can have images. It is required to [create a stage](https://github.com/TheGLander/BadCanvasGameEngine/wiki/BCGE.Stage()) first.
# Usage
```JS
var sprite1 = new BCGE.Sprite([x, y, degree], image)
```
### Parameters
* ``[x, y, degree]`` - The position(x, y) and degree of the sprite.(``[0, 0, 0]`` by default)
  1. ``x`` - The [sprite's X coordinate](https://github.com/TheGLander/BadCanvasGameEngine/wiki/Sprite.x). (``0`` by default)
  2. ``y`` - The [sprite's Y coordinate](https://github.com/TheGLander/BadCanvasGameEngine/wiki/Sprite.y). (``0`` by default)
  3. ``degree`` - The sprite's angle. (W.I.P) (``0`` by default)
* ``image`` - The sprite's image.(No default value)
### Example
```JS
var door = new BCGE.Sprite([10, 25, 0],"door.png")
```
# Values
### Not Functions
* ``x`` - The sprite's X coordinate.
* ``y`` - The sprite's Y coordinate.
* ``id`` - The sprite's id, auto assigned.
* ``image`` - The sprite's image(Name).
* ``physics`` - The physic engine object, empty with physics off for the object.
### Functions
* ``delete`` - Deletes the Sprite.
* ``togglePhysics`` - Turn on physics for the object.