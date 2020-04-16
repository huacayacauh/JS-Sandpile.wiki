# Structure

``Sandpiles.html`` uses functions from all JS files (in ``js/`` folder), however if one JS file is missing, the corresponding buttons or features will produce an error but will not block the rest of the app.

All JS files in ``Features/`` and ``TilingPresets/`` rely exclusively on ``App.js`` and ``Tiling.js``.

``App.js`` relies on ``Tiling.js`` and ``Features/ChangeDisplay.js``.

Apart from that, all files are mutually independent, each one adding either a Feature or a Tiling Preset.


# Main Objects

A ``Tile`` contains:  
* an ``id`` (expected to be unique) which can be anything (Arrays may be convenient),
* an Array of its ``ǹeighors``' ``id`` and
  ``undefined`` if there is no neighbor (for tiles on the border), note that
  if ``neighbors[i]`` contains something not corresponding to a tile's ``id``, it will be considered as ``undefined`` by the ``Tiling`` constructor,
* an Array of points of the form ``[x_1,y_1,x_2,y_2,...,x_k,y_k]`` defining its ``bounds``, _i.e._ the vertices of the polygon to be drawn in the Canvas,
* its stability threshold ``lim`` (it will topple when ``sand >= lim``).

A ``Tiling`` is constructed from an Array of ``Tile``.

# Debug tips

In _Mouse controls_ panel there is a ``Select`` option printing a ``Tile`` Object in the JS Console. Although ``id``s are recomputed when calling ``new Tiling(...)``, one may get useful debug information.

It may also be convenient to set some tile ``.sand`` content to non-zero in order to identify it.

# Creating a new Tiling Preset

## 1. Create a file ``mytilingscript.js`` in ``TilingPresets/`` folder

This file must, at the end, have a function returning a new ``Tiling`` Object.
It may be convenient to have a function to create a new ``Tile`` Object at some position, and then call it many times to create your ``Tiling`` Object.
This is the idea explained below, and if you are interested in creating a tiling obtained by substitution, see our [Substitution API](TODO).

#### Making the Tiles

The ``Tile`` Objects are best constructed via a function, taking as inputs useful arguments to place it (such as the positions ``x,y`` of the tile).
This function should build the tile's ``id``, ``neighbors``, ``bounds``, and ``lim``, based on its parameters, and return a new ``Tile`` Object.

Example for a square tiling:
```javascript
function mytile(x, y){
  var id = [x, y];
  var neighbors = [];
  neighbors.push([x-1, y]);
  neighbors.push([x+1, y]);
  neighbors.push([x, y-1]);
  neighbors.push([x, y+1]);
  var bounds = [];
  bounds.push(x, y);
  bounds.push(x+1, y);
  bounds.push(x+1, y+1);
  bounds.push(x, y+1);	
  return new Tile(id, neighbors, bounds, 4);
}
```

#### Making the Tiling

Once the code is done for one tile, the ``Tiling`` is just made from an Array of ``Tile``.
By passing the desired parameters to ``mytile``, we are able to build the tiles in any way we like, and return a new ``Tiling`` Object.

The function creating your tiling should follow a special declaration pattern:
```javascript
Tiling.mytiling = function({<parameter_1>,...,<parameter_k>}={}){
  var tiles = [];
  // your code to create the desired Tile Object
  // by making calls to tiles.push(mytile(...));
  return new Tiling(tiles);
}
```
where ``<parameter_i>`` is one of ``height``, ``width``, ``size``, ``iterations``.
The app will then automatically prompt the user for the parameters required to construct your tiling.
The parameters are optional.

Example for a square tiling:
```javascript
Tiling.mytiling = function({width, height}={}){
  var tiles = [];
  for(let i = 0; i < width; i++){
    for(let j = 0; j < height; j++){
      tiles.push(mytile(i, j));
    }	
  }
  return new Tiling(tiles);
```

## 2. Edit ``Sandpiles.html``

Once the tiling generation JS file is done, you need to add an item to the ``Tiling selection`` menu:
```javascript
<option value="mytiling">Name of my tiling</option>
```
**caution: the value of this option and the name of the tiling function must match exactly.**

And of course, include ``mytilingscript.js`` at the end of ``Sandpiles.html``:
```javascript
<script src="./js/TilingPresets/mytilingscript.js"></script>
```
You are done!