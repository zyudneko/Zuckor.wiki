`BCGE.Stage()` is a constructor.
It starts the rendering process, requires a `<div>` with the ID of "game".
## Usage
```JS
new BCGE.Stage({Parameters})
```

## Parameters
* `width` - The canvas's width.
* `height` - The canvas's height.
* `color` - The canvas's background color, must be recognisable by CSS. 
### Example
```JS
new BCGE.Stage({width:500, height:500, color:"red"})