# Structure

All files in /Features and /TilingPresets rely exclusively on App.JS and Tiling.JS.
They all are mutually independant, each one adding either a feature or a Tiling Preset.

# Objects

A ``Tile`` contains:  
* an ``id`` (expected to be unique) which can be anything (lists may be convenient),
* a list of its ``ǹeighors``'s ``id``s,
* a list of points of the form ``[x1,y1,x2,y2,...,xk,yk]`` defining its ``bounds``,
* its stability threshold ``lim`` (it will topple when ``sand >= lim``).

A ``Tiling`` is simply a list of ``Tile``s.

# Creating a new Tiling Preset
## Create a .JS file
First of all, we create a .JS file, **myScript**.JS containing the new Preset, and move it to /js/TilingPresets/ .

This file must include both the definition of a new Tile, if needed, and the definition of the Tiling.

### Making the Tile
The Tile is best defined with a function, taking as an input useful arguments to construct the Tiling, such as the position x,y of the tile for example, if you are building a square Tiling.

> function **myTile**(_any parameters_)

This function should build the Tile's ``id``, ``neighbors`` list, ``bounds`` list and ``lim``, based on its parameters.

As an example for a square Tiling, here is what this function could look like :

> function **myTile**(x, y){
``
	// Creates the Tile in position x, y of a square Tiling

	var id = [x, y];
	
	var neighbors = [];
	
	/*if(x > 0) neighbors.push([x-1, y]);
	if(x < xMax-1) neighbors.push([x+1, y]);
	if(y > 0) neighbors.push([x, y-1]);
	if(y < yMax-1) neighbors.push([x, y+1]);*/
	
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
``

### Making the Tiling

## Edit Sandpiles.html
an option in the Sandpiles.html preset selection dropdown, as follows :

> <-- Other Presets !-->

> \<option value="**myPreset**"> Preset Name \</option>

> <-- Other Presets !-->

Once this is done, create a .JS file which will contain the new Preset, and include it at the end of Sandpiles.html :

> \<script src="./js/TilingPresets/**myScript**.js"></script>



Tiling.sqTiling = function(cmap, {width, height}={}){
	// Creates a Tiling corresponding to a square Tiling of dimensions width, height
	
	var tils = [];

	for(var j = 0; j < width; j++){
		for(var i = 0; i < height; i++){
			tils.push(Tile.squareTile(j, i));
		}	
	}

	return new Tiling(tils);
}