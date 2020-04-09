# What?

``TilingPresets/SubsitutionAPI.js`` can help users implement tilings obtained by substitution.  
That's a [vast world](http://tilings.math.uni-bielefeld.de/substitution/)!

Examples can be found in ``TilingPresets/PenroseP2Substitution.js`` and ``TilingPresets/PenroseP3Substitution.js``, which use this API to create respectively [Penrose P2 (kite-dart)](http://tilings.math.uni-bielefeld.de/substitution/penrose-kite-dart/) and [Penrose P3 (rhomb)](http://tilings.math.uni-bielefeld.de/substitution/penrose-rhomb/) tilings obtained by substitution.

# General

Tile ``id``s are Array of things (_e.g._ String) with:
* element ``[0]`` is the tile type,
* element ``[1]`` is unique in the base tiling,
* each subsequent element identifies children of a parent tile.

The API will use ``id.push(...)``.  
**These identifiers must be unique.**

How to use this API?  
**TODO:** an outline with links

Note that _side effect_ means a function modifies directly the Objects it receives as argument.

# 1. Base ``Tile`` Objects

User creates base ``Tile`` Objects
Each base tile is a global variable, used at step 7 to create base tilings.
Each one must have:
* a unique ``id`` identifying the tile type, _e.g._ ``['kite']`` or ``['dart']``,
* ``bounds`` (sounds reasonable that a pair of them is ``(0,0)``),
* ``neighbors`` may be left empty ``[]``,  
  or set all neighbors as _undefined_ ``[undefined,undefined,...,undefined]``  
  (remember this when creating your base tiling at step 7),
* ``lim``.

It may be useful for the substitution implementation (step 2) to have some ``typeX2typeY`` method,
converting (by side effect) some tile of _typeX_ to _typeY_
at the _same position_ with the _same orientation_,
_e.g._ ``Tile.prototype.kite2dart = function(){ update id[0] and move bounds }``.
Geometric point transformations provided by ``Utils/Geometry.js`` may be useful:
* ``scalePoint(xA, yA, xB, yB, f)`` scales ``A`` towards ``B`` by factor ``f`` (homothecy), returns ``[new_xA,new_yA]``,
* ``shiftPoint(xA, yA, xB, yB)`` shifts ``A`` by vector ``B``, returns ``[new_xA,new_yA]``,
* ``rotatePoint(xA, yA, xB, yB, a)`` rotates ``A`` around ``B`` by angle ``a`` (in radian), returns ``[new_xA,new_yA]``  
(caution: ``a`` positive = counterclockwise, ``a`` negative = clockwise).

# 2. Tile substitution

User creates ``function mysubstitution(tile){...}`` implementing the tile to tiles substitution.

input:
* a Tile to be substituted

output:
* (Array of) Tile replacing the input tile

It will be called at each iteration as a ``flatMap`` to the current Array of ``Tile``.

The following methods may be useful:
* ``Tile.myclone()`` to _clone_ the parent tile
* ``Tile.typeX2typeY()`` to convert between tile types (keeping _position_ and _orientation_)
* ``Tile.scale(...)``
* ``Tile.rotate(...)``
* ``Tile.shift(...)``

Depending on how you initialize neighbors and code neighbors computation:
* ``Tile.resetNeighbors()`` resets all existing ``neighbors`` Array elements to ``undefined``

Newtiles are supposed to be scaled (down) by ``1/ratio``
with ``ratio`` the value passed to ``substitute`` at step 7.

User may use ``switch(tile.id[0]){...}`` to handle the different tile types.

The substitution may create duplicated tiles, _i.e._ child tiles from two parent neighboring tiles, which (the child tiles) overlap completely. This is then handled at step 3.

