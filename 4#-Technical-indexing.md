**All files except Tiling Presets currently contains indexed parts, in order to simplify code navigation.**

**This part of the wiki is generated through a (rather ugly) python script and compiles all descriptions and references of indexed parts. It is strongly advised to search anything here before diving into the code.**

**Once you find the section you are interested in, simply open the corresponding file and perform a search in the file for the section index.**

# app.js

	// ################################################
	//
	// 	[ 1.0 ] 	Main class of the application
	//			
	//		Creates the THREE.js canvas containing
	//		the interesting part of the app.
	//
	// ################################################

		// ------------------------------------------------
		// 	[ 1.1 ] 	Re-sizing of the Canvas
		// ------------------------------------------------

	// ################################################
	//
	// 	[ 2.0 ]		Application state variables
	//			
	//		Shared and used between many files
	//
	// ################################################
	// ################################################
	//
	// 	[ 3.0 ]		Tiling manipulation controls
	//			
	//		See Tiling.js [ 2.0 ]
	//
	// ################################################

		// ------------------------------------------------
		// 	[ 3.1 ] 	Apply one sandpile step
		//		Tiling.js [ 2.2 ] [ 2.6 ]
		// ------------------------------------------------


		// ------------------------------------------------
		// 	[ 3.2 ] 	Apply multiple steps and color
		//		Tiling.js [ 2.2 ] [ 2.6 ]
		// ------------------------------------------------


		// ------------------------------------------------
		// 	[ 3.3 ] 	Assign sandpile identity to
		//				the currentIdentity variable.
		//		Tiling.js [ 2.4 ] [ 2.5 ]
		// ------------------------------------------------


		// ------------------------------------------------
		// 	[ 3.4 ] 	Stabilize the current Tiling
		//		Tiling.js [ 2.5 ]
		// ------------------------------------------------


		// ------------------------------------------------
		// 	[ 3.5 ] 	Empty the Tiling
		//		Tiling.js [ 2.4 ]
		// ------------------------------------------------


		// ------------------------------------------------
		// 	[ 3.6 ] 	Adding, Subtracting and setting
		//				complex operations over the
		//				current Tiling.
		//		
		//		This section could be improved ...
		//
		//		Tiling.js [ 2.3 ] [ 2.4 ] [ 2.5 ]
		//
		// ------------------------------------------------

	// ################################################
	//
	// 	[ 4.0 ]		Tiling display controls
	//			
	//		See Tiling [ 2.0 ]
	//
	// ################################################

		// ------------------------------------------------
		// 	[ 4.1 ] 	Main play function
		// ------------------------------------------------


		// ------------------------------------------------
		// 	[ 4.1 ] 	Either play, or pause
		// ------------------------------------------------


		// ------------------------------------------------
		// 	[ 4.2 ] 	Shift hue of selected tile
		//			
		//			Called by a routine.
		// ------------------------------------------------


		// ------------------------------------------------
		// 	[ 4.3 ] 	Display border of tiles.
		// ------------------------------------------------


		// ------------------------------------------------
		// 	[ 4.4 ] 	Draws currentTiling on
		//				the THREE.js Canvas.
		//
		//		App.js [ 1.0 ]
		// ------------------------------------------------

	// ################################################
	//
	// 	[ 5.0 ]		Misc Functions
	//
	// ################################################

		// ------------------------------------------------
		// 	[ 5.1 ] 	JS implementation of sleep
		// ------------------------------------------------


		// ------------------------------------------------
		// 	[ 5.2 ] 	Refresh the zoom according to
		//				the html element.
		//
		//			Called by a routine.
		// ------------------------------------------------


		// ------------------------------------------------
		// 	[ 5.3 ] 	Locally saves tiling
		// ------------------------------------------------


		// ------------------------------------------------
		// 	[ 5.4 ] 	Check stability by alternatively
		//				copying and comparing iterations.
		//
		//			Called by a routine.
		// ------------------------------------------------

	// ################################################
	//
	// 	[ 6.0 ]		Mouse Click
	//			
	//		See Tiling 
	//
	// ################################################


# Tiling.js

	// ################################################
	//
	// 	[ 1.0 ] 	Representation of any Tile
	//
	//		The tile contains a list of its neighbors,
	//		all tiles are included in a Tiling.			
	//		See [ 2.0 ]
	//
	// ################################################
	// ################################################
	//
	// 	[ 2.0 ] 	Representation of any Tiling
	//			
	//		This class contains maily a list of
	//		Tiles, which themselves contains 
	//		references to their neighbors.
	//
	//		This class also contains the THREE.js
	//		Object displayed in the app.
	//
	// ################################################

		// ------------------------------------------------
		// 	[ 2.1 ] 	The class takes in lists
		//				of numbers, which are packed
		//				3 by 3 to create the points
		//				of the figure and their colors.
		//				
		//		Things could be improved a bit here,
		//		colormap should be optional, WireFrame
		//		should be constructed and not given.
		//				
		// ------------------------------------------------


		// ------------------------------------------------
		// 	[ 2.2 ] 	Apply one sandpile step
		// ------------------------------------------------


		// ------------------------------------------------
		// 	[ 2.3 ] 	Basic operation functions
		// ------------------------------------------------


		// ------------------------------------------------
		// 	[ 2.4 ] 	"Everywhere" operations
		// ------------------------------------------------


		// ------------------------------------------------
		// 	[ 2.5 ] 	Complex operations
		// ------------------------------------------------


		// ------------------------------------------------
		// 	[ 2.6 ] 	Coloring and display
		// ------------------------------------------------




# ChangeDisplay.js

	// ################################################
	//
	// 	[ 1.0 ] 	GUI Functions
	//
	//		Used directly by Sandpiles.html
	//
	// ################################################

		// ------------------------------------------------
		// 	[ 1.1 ] 	Display various measures
		//				of the current Tiling.
		//
		//		See Stats.js [ 1.0 ]
		//
		// ------------------------------------------------

	// ################################################
	//
	// 	[ 2.0 ] 	Color picking window
	//
	//		See Tiling.js [ 2.0 ] and [ 2.6 ]
	//		for the use of colormaps.
	//
	// ################################################

		// ------------------------------------------------
		// 	[ 2.1 ] 	Re-build the content of the
		//				modal every-time we open it
		// ------------------------------------------------


		// ------------------------------------------------
		// 	[ 2.2 ] 	Manages presets
		//
		//		This section could be improved.
		// ------------------------------------------------

	// ################################################
	//
	// 	[ 3.0 ] 	Misc display Functions
	//
	//		Used directly by Sandpiles.html
	//
	// ################################################




# Harmonics.js

	// ################################################
	//
	// 	[ 1.0 ] 	Apply Square Tiling harmonics
	//
	// ################################################




# ImportExport.js

	// ################################################
	//
	// 	[ 1.0 ] 	JSON Translation of Tilings
	//
	// ################################################
	// ################################################
	//
	// 	[ 2.0 ] 	Tiling Download
	//
	// ################################################




# Roundness.js

	// ################################################
	//
	// 	[ 1.0 ] 	Measures the roundness of
	//				the operation max_stable +
	//				Identity.
	//				Calculates radius by estimating
	//				the center of mass of the tiling,
	//				or by measuring from the center
	//				of canvas space.
	//
	//		This section could be improved.
	//			-> Make a better center estimation
	//			-> Let the user choose or not to compute the estimated center
	//			-> Apply direclty max_stable + identity
	//
	// ################################################
	// ################################################
	//
	// 	[ 2.0 ] 	Creates a file corresponding
	//				to all measures of roundness
	//
	// ################################################
	// ################################################
	//
	// 	[ 3.0 ] 	Roundness file download
	//
	//		Same as ImportExport.js [ 2.0 ]
	//
	// ################################################




# Stats.js

	// ################################################
	//
	// 	[ 1.0 ]		Produces various measure of the
	//				toppling of the Tiling.
	//
	// ################################################
	// ################################################
	//
	// 	[ 2.0 ] 	Stats file download
	//
	//		Same as ImportExport.js [ 2.0 ]
	//
	// ################################################

