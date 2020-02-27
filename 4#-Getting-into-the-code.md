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

Each Preset is first created by adding an option in the Sandpiles.html preset selection dropdown, as follows :

> <-- Other Presets !-->

> \<option value="**myPreset**"> Preset Name \</option>

> <-- Other Presets !-->

Once this is done, create a .JS file which will contain the new Preset. Include it at the end of Sandpiles.html :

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