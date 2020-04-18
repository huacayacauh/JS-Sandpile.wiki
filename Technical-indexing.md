# app



// 	[ 1.0 ] 	Main class of the application

//			

//		Creates the THREE.js canvas containing

//		the interesting part of the app.

//





// 	[ 2.0 ]		Application state variables

//			

//		Shared and used between many files

//







// 	[ 3.0 ]		Tiling manipulation controls

//			

//		See Tiling.js [ 2.0 ]

//



// 	[ 3.1 ] 	Apply one sandpile step

//		Tiling.js [ 2.2 ] [ 2.6 ]

// ------------------------------------------------



// 	[ 3.2 ] 	Apply multiple steps and color

//		Tiling.js [ 2.2 ] [ 2.6 ]

// ------------------------------------------------



// 	[ 3.3 ] 	Assign sandpile identity to

//				the currentIdentity variable.

//		Tiling.js [ 2.4 ] [ 2.5 ]

// ------------------------------------------------



// 	[ 3.4 ] 	Stabilize the current Tiling

//		Tiling.js [ 2.5 ]

// ------------------------------------------------



// 	[ 3.5 ] 	Empty the Tiling

//		Tiling.js [ 2.4 ]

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



// 	[ 4.0 ]		Tiling display controls

//			

//		See Tiling [ 2.0 ]

//



// 	[ 4.1 ] 	Main play function

// ------------------------------------------------



// 	[ 4.2 ] 	Either play, or pause

// ------------------------------------------------



// 	[ 4.3 ] 	Shift hue of selected tile

//			

//			Called by a routine.

// ------------------------------------------------



// 	[ 4.4 ] 	Display border of tiles.

// ------------------------------------------------



// 	[ 4.5 ] 	Draws currentTiling on

//				the THREE.js Canvas.

//

//		App.js [ 1.0 ]

// ------------------------------------------------



// 	[ 5.0 ]		Misc Functions

//



// 	[ 5.1 ] 	JS implementation of sleep

// ------------------------------------------------



// 	[ 5.2 ] 	Refresh the zoom according to

//				the html element.

//

//			Called by a routine.

// ------------------------------------------------



// 	[ 5.3 ] 	Locally saves tiling

// ------------------------------------------------



// 	[ 6.0 ]		Mouse Click

//			

//		See Tiling 

//





# Tiling



// 	[ 1.0 ] 	Representation of any Tile

//

//		The tile contains a list of its neighbors,

//		all tiles are included in a Tiling.			

//		See [ 2.0 ]

//







// 	[ 2.0 ] 	Representation of any Tiling

//			

//		This class contains maily a list of

//		Tiles, which themselves contains 

//		references to their neighbors.

//

//		This class also contains the THREE.js

//		Objects displayed in the app.

//

















# Tiling2



// 	[ 1.0 ] 	Representation of any Tile

//

//		The tile contains a list of its neighbors,

//		all tiles are included in a Tiling.			

//		See [ 2.0 ]

//



// 	[ 2.0 ] 	Representation of any Tiling

//			

//		This class contains maily a list of

//		Tiles, which themselves contains 

//		references to their neighbors.

//

//		This class also contains the THREE.js

//		Objects displayed in the app.

//

















# ChangeDisplay



// 	[ 1.0 ] 	GUI Functions

//

//		Used directly by Sandpiles.html

//



// 	[ 2.0 ] 	Color picking window

//

//		See Tiling.js [ 2.0 ] and [ 2.6 ]

//		for the use of colormaps.

//







// 	[ 3.0 ] 	Misc display Functions

//

//		Used directly by Sandpiles.html

//





# Harmonics



// 	[ 1.0 ] 	Apply Square Tiling harmonics

//





# ImportExport



// 	[ 1.0 ] 	JSON Translation of Tilings

//



// 	[ 2.0 ] 	Tiling Download

//





# Roundness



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



// 	[ 2.0 ] 	Creates a file corresponding

//				to all measures of roundness

//



// 	[ 3.0 ] 	Roundness file download

//

//		Same as ImportExport.js [ 2.0 ]

//





# Stats



// 	[ 1.0 ]		Produces various measure of the

//				toppling of the Tiling.

//



// 	[ 1.1 ] 	Display various measures

//				of the current Tiling.

//

// ------------------------------------------------



// 	[ 2.0 ] 	Stats file download

//

//		Same as ImportExport.js [ 2.0 ]

//





# AmmannBeenkerA5Substitution



// [7.1] construct "Ammann-Beenker by subst" tiling by substitution

// 





# BirdsBeesSubstitution



// [7.1] construct "Birds and Bees 1 by subst" tiling by substitution

// 





# PenroseP2Substitution



// [7.1] construct "P2 (kite-dart) Sun by subst" tiling by substitution

// 



// [7.2] construct "P2 (kite-dart) Star by subst" tiling by substitution

// 





# PenroseP3Substitution



// [7.1] construct "P3 (rhomb) Star1 by subst" tiling by substitution

// 



// [7.2] construct "P3 (rhomb) Star2 by subst" tiling by substitution

// 



// [7.3] construct "P3 (rhomb) Sun by subst" tiling by substitution

// 





# PenroseTiling



// 	[ 1.0 ] 	Penrose generation main variables

//



// 	[ 2.0 ] 	Penrose generation main functions

//



// 	[ 3.0 ] 	Penrose generation split functions

//



// 	[ 4.0 ] 	Penrose generation functions

//



// 	[ 5.0 ] 	Convert Penrose tilings to

//				Tiling objects.

//





# SubstitutionAPI



// [0.1] toolbox: convert an id array to a key (used in maps)

//



// [0.2] toolbox: test if two id Arrays are equal

//



// [3.1]

// data structure storing informations about the potential

// duplicated children of a parent tile

//

// meaning:

// if parent is 'ptype' and parent.neighbors['index'] is 'potype',

// then "'id' child of parent" is a duplicate of

// "'oid' child of parent.neighbors['index']" (both are 'type')

//



// [3.2]

// data structure storing informations about the potential

// duplicated children of a parent tile,

// when this also depends on the matching side of neighbor tile

// (thus on the orientation of the neighboring tile)

//

// meaning:

// if parent is 'ptype' and parent.neighbors['index'] is 'potype',

// and if furthermore the former is neighbor 'oindex' of the latter,

// then "'id' child of parent" is a duplicate of

// "'oid' child of parent.neighbors['index']" (both are 'type')

//



// [3.3]

// construct a map of duplicated tiles:

// * idkey of duplicated -> id of original

// from:

// * an Array of DupInfo

// * an Array of Tile

//



// [3.4] 

// check if child id of pid is a duplicated tile, with

// * newdup the map of duplicated tiles

// * pid the parend of id (Array)

// * id the child id (last part)

// * type the child type



// remark: no need to fill the neighbors of duplicated tiles (see isDup at [3.3])

//

// remark: the cleaning of duplicated tiles at step [5] will update the

// neighbors which are duplicated tiles. It means that you may set as neighbors

// some tiles which turn out to be duplicated, the replacement for the original

// tile will be handled automatically from your 'mydupinfos'

//

// remark: maps (aka dictionaries) may be useful to get the neighbor of a neighbor,

// do not forget to use id2key(id) (see [0.1]) when calling .has and .get methods.

// 

// see useful methods [4.1] to [4.3]

//



// [4.1] set some neighbor of a newtile

// modifies

// * tilesdict (map of tiles with id2key)

// by adding child nid (of type ntype) of pnid as neighbor number i

// of child id (of type type) of pid, with:

// * pid the parent id (Array)

// * id the child id (last part)

// * type the child type

// * i the neighbors index (integer)

// * pnid the neighbors parent id (Array)

// * nid the neighbors id (last part)

// * ntype the neighbors type

//



// [4.2] set some neighbor of a newtile as undefined

// similar to setNeighbor

// 



// [4.3] set some neighbor of a newtile and check if this neighbor is duplicated

// (if it is then set the original as neighbor)

// similar to setNeighbor

// CAUTION: not useful because clean updates duplicated tiles in neighbors

// 



// then user will provide a correspondance method (see [6.2] and [7])

// 

// remark: it is expected that tile.bounds.length = 2*tile.neighbors.length

//

// remark: this takes into account rounding error in coordinates computation,

// up to a distance between two points (expected to be identical) less than:



// [6.1] toolbox

// 



// [6.2] neighbors' index to bounds' indices correspondence, for each tile type,

//       in order to fill the second par of the Map:

//       'type' -> Array of neighbors.length Arrays of four indices

//       (these latter corresponding to bounds)

//

// default one: tile.neighbors[i] corresponds to

// segment (tile.bounds[2*i],tile.bounds[2*i+1]) -- (tile.bounds[2*i+2 %_],tile.bounds[2*i+3 %_])

// may be constructed via the method below, as it depends on input:

// * number of neighbors



// [6.3] findneighbors

//

// input:

// * Array of tiles

// * Map of tiles (idkey -> tile)

// * neighbors2bounds (n2b) is a Map

//   tile 'type' -> Array of neighbors.length Arrays of four indices

// output:

// * number of matching segments founds

//



// [6.4] set undefined neighbors for lazy user, by side effet

//





# Geometry



// [1.0] geometric transformations of points



// [1.1] scale point A towards point B by factor f (homothecy)

//       return the new coordinates for point A



// [1.2] shift point A by vector B

//       return the new coordinates for point A



// [1.3] rotate point A around point B by angle a (in radian)

//       return the new coordinates for point A

//       caution: a positive = counterclockwise

//                a negative = clockwise






