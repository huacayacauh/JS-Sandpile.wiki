# Main Architeture

```diff
! TODO: improve this section.
```

``JS-Sandpile.html`` uses functions from all JS files (in ``js/`` folder), however if one JS file is missing, the corresponding buttons or features will produce an error but will not block the rest of the app.

All JS files in ``Features/`` and ``TilingPresets/`` rely exclusively on ``app.js`` and ``Tiling.js``.

``app.js`` relies on ``Tiling.js`` and ``Features/ChangeDisplay.js``.

Apart from that, all files are mutually independent, each one adding either a Feature or a Tiling Preset.

The tiling is render with library [three.js](https://threejs.org/).

# Main Objects

### ``Tile``

A ``Tile`` contains:  
* an ``id`` (expected to be unique) which can be anything (Arrays may be convenient),
* an Array of its ``ǹeighors``' ``id`` and
  ``undefined`` if there is no neighbor (for tiles on the border), note that
  if ``neighbors[i]`` contains something not corresponding to a tile's ``id``, it will be considered as ``undefined`` by the ``Tiling`` constructor,
* an Array of points of the form ``[x_1,y_1,x_2,y_2,...,x_k,y_k]`` defining its ``bounds``, _i.e._ the vertices of the polygon to be drawn in the Canvas,
* its ``sand`` content (integer), and its ``prevSand`` content (for implementation purpose only),
* its stability threshold ``limit`` (it will topple when ``sand >= limit``).

The ``Tile`` constructor is invoked as ``new Tile(id, neighbors, bounds, limit);``. One may then manually set some ``.sand`` content for decoration (default at ``0``).

### ``Tiling``

A ``Tiling`` is constructed from an Array of ``Tile``.  
The constructor is invoked as ``new Tiling(tiles);``, with two optional arguments:
* a ``Boolean`` to show (``false``) or hide (``true``) the tiling. Default is ``false``, user may have no reason to set it to ``false`` (copies of the tiling configuration are hidden during some operations such as identity computation, via the ``Tiling`` method ``.hiddenCopy()``).
* a ``Boolean`` to do nothing (``false``) or recenter (``true``) the tiling. The recentering puts coordinate ``(0,0)`` at the barycenter of all tile bounds. 

Main attributes of a ``Tiling``:
* ``tiles`` is the Array of ``Tile``,
* ``identity`` stores the identity configuration.
* ``mesh`` (computer by the constructor) is the colored ``three.Mesh`` corresponding to the tiling (tiles are cut into triangles with ``Utils/earcut.js``),
* ``wireFrame`` (computer by the constructor) is the ``three.LineSegments`` of tile edges.

Main methods of ``Tiling``:
* ``iterate()`` computes one sandpile step,
* ``stabilize()`` reaches the stable configuration,
* ``get_identity()`` computes the identity element of the sandpile group once, then recovers it from attribute ``identity``,
* ``colorTiles()``, sets the color of each tile and (updates attribute ``mesh`` by calling ``colorTile`` on all elements of ``tiles`` Array),
* many configuration manipulations (sand number/addition/subtraction at one position/everwhere, etc).

# Debug tips

In _Mouse controls_ panel there is a ``Select`` option printing a ``Tile`` Object in the JS Console. Although ``id``s are recomputed when calling ``new Tiling(...)``, one may get useful debug information. Default is ``false``.

It may also be convenient to set some tile ``.sand`` content to non-zero in order to identify it.
