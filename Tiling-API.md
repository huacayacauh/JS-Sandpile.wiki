The implementation of Sandpiles is made with two classes, the Tile class and the Tiling class.

The Tile class contains its level of sand as an Integer, and an Array of its neighboors. On the other hand, the Tiling class is mainly Array of Tile objects, and the THREE.js representation of that Array.

# Tile class 
> /js/Tiling.js

`Tile(int id, Array neighboors, Array points, Integer toppleLimit)`
## Attributes
* Integer **id**
* Integer **prevSand**
* Integer **sand**
* Array **neighboors**
* Array **pointsIndexes**
* Integer **limit**
## Methods
* static Tile **squareTile**
> /js/Tiling.js

* static Tile **triTile**
> /js/TriTiling.js

* static Tile **hexTile**
> /js/HexTiling.js



## Hello
### Hey
> wow
***
impressive