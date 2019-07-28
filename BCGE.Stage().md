`BCGE.Stage()` is a constructor.
It starts the rendering process, uses the.
## Usage
```JS
new BCGE.Stage({Parameters})
```

## Parameters
All parameters are optional
* `width` - The canvas's width.(``100px`` by default)
* `height` - The canvas's height.(``100px`` by default)
* `color` - The canvas's background color, must be recognisable by CSS. (``undefined`` by default)
* `canvas` -  The canvas HTML object.(``First <canvas> with id of "game"`` by default)
* `framerate` -  The rendering speed in Frames Per Seconds(``1000`` by default)
### Example
```JS
new BCGE.Stage({width:500, height:500, color:"red", canvas:document.getElementById("canvasForGame"),framerate:60})