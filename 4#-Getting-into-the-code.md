# Structure

Sandpiles.html uses functions from all JS files, however if one JS file is missing, the corresponding buttons or features will produce an error but will not block the rest of the app.

All JS files in /Features and /TilingPresets rely exclusively on App.JS and Tiling.JS.

App.JS relies on Tiling.JS and /Features/ChangeDisplay.JS.

Apart from that, all files are mutually independant, each one adding either a feature or a Tiling Preset.


# Objects

A ``Tile`` contains:  
* an ``id`` (expected to be unique) which can be anything (lists may be convenient),
* a list of its ``ǹeighors``'s ``id``s,
* a list of points of the form ``[x1,y1,x2,y2,...,xk,yk]`` defining its ``bounds``, the vertices of the polygon to be drawn in the Canvas,
* its stability threshold ``lim`` (it will topple when ``sand >= lim``).

A ``Tiling`` is simply a list of ``Tile``s.

# Creating a new Tiling Preset
## Create a .JS file
First of all, we create a .JS file, **myScript**.js containing the new Preset, and move it to /js/TilingPresets/ .

This file must include both the definition of a new Tile, if needed, and the definition of the Tiling.

### Making the Tile
The Tile is best defined with a function, taking as an input useful arguments to construct the Tiling, such as the position x,y of the tile for example, if you are building a square Tiling.

> function **myTile**(_any parameters_)

This function should build the Tile's ``id``, ``neighbors``, ``bounds``, and ``lim``, based on its parameters, and return a ``Tile`` object.

As an example for a square Tiling, here is what this function could look like :

> function **myTile**(x, y)
```var id = [x, y];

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
```

### Making the Tiling
Once the code is done for one Tile, the Tiling is made from just a list of Tiles. By passing the desired parameters to **myTile**, we are able to build the tiles in any way we like, and return a ``Tiling`` object.

> Tiling.**myTiling** = function(_Tiling parameters_)

Here, _Tiling parameters_ consists of one or more of the four parameters _height_, _width_, _size_, _iterations_.

These parameters are optionnal and are written in the function as {_parameter1_, _parameter2_} = {}.

Again as an example for a square Tiling, here is what this function could look like :

> Tiling.**myTiling** = function({width, height}={}){
```
var tiles = [];

for(var i = 0; i < width; i++){
  for(var j = 0; j < height; j++){
    tiles.push(myTile(i, j));
  }	
}

return new Tiling(tiles);
```

## Edit Sandpiles.html
Once the Tiling is done, the only part left is to add an option in the Sandpiles.html preset selection dropdown, as follows :

> \<option value="**myTiling**"> Preset Name \</option>

**It is important that the value of this option and the name of the Tiling function matches exactly.**
And of course, include **myScript**.js at the end of Sandpiles.html :

> \<script src="./js/TilingPresets/**myScript**.js"></script>

And done ! You should now see your preset appear when launching the app.



