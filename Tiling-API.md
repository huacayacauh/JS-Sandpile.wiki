The implementation of Sandpiles is made with two classes, the Tile class and the Tiling class.

The Tile class contains mainly its level of sand as an Integer, and an Array of its neighboors. On the other hand, the Tiling class is simply Array of Tile objects, and the THREE.js representation of that Array.

# Tile class 
> /js/Tiling.js

`Tile(int id, Array neighboors, Array points, Integer toppleLimit)`
## Attributes
* Integer **id**
* Integer **sand**
* Array **neighboors**
* Integer **prevSand**
* Array **pointsIndexes**
* Integer **limit**
## Methods
### _static_ Tile squareTile
> /js/Tiling.js

### _static_ Tile triTile
> /js/TriTiling.js

### _static_ Tile hexTile
> /js/HexTiling.js



## Hello
### Hey
> wow
***
impressive