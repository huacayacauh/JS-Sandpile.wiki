# Structure

All files in /Features and /TilingPresets rely exclusively on App.JS and Tiling.JS.
They all are mutually independant, each one adding either a feature or a Tiling Preset.

# Creating a new Tiling Preset

Each Preset is first created by adding an option in the Sandpiles.html preset selection dropdown, as follows :

> <-- Other Presets !-->

> \<option value="myPreset"> Preset Name \</option>

> <-- Other Presets !-->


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