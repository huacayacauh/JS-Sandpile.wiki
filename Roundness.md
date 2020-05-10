Click on the _Roundness_ button creates a file with the roundness measures, from the code in ``Features/Roundness.js``.
Try to run the stabilization of _Max stable_ + _Identity_ on some tiling, and you will understand why we are talking about some "roundness".

# Definition

The formal definition is given is [this arXiv article](TODO). Given a configuration, the set of tiles is partitioned into:
* ``outerTiles`` for ``Tile`` Object ``t``  having ``t.sand = t.limit-1`` grains **and** connected to the border by a path of tiles also having ``.sand = .limit-1``,
* ``innerTiles`` for all other ``Tile`` Objects.

Then:
* the ``outerRadius`` is the biggest radius of a circle centered on ``(0,0)`` and having all ``outerTiles`` in its exterior (inscribed),
* the ``innerRadius`` is the smallest radius of a circle centered on ``(0,0)`` and having all ``innerTiles`` in its interior (circumscribed).

The ``roundness`` of the configuration is the difference ``innerRadius - outerRadius``.

# Implementation

The event listener calls asynchronously (``await``) the main function ``makeRoundnessFile`` on the current Tiling (``currentTiling``), which returns a file containing the roundness measures, formatted as one line of the form ``innerRadius/outerRadius/roundness,`` per step (we plan to create graphics using our beloved [tikz](https://www.ctan.org/tex-archive/graphics/pgf/)), from _Max stable_ + _Identity_ to _Max stable_ (included).

### Technical considerations

Since tiles are polygons, the radius of a **circumscribed** circle (which is convex, that's the trick) can simply be computed as a ``Math.max`` on the distances of each tile ``bounds`` to coordinate ``(0,0)``, themselves computed with ``distance(xA,yA,xB,yB)`` from ``Utils/Geometry.js``. However the **inscribed** circle may be tangent to some tile edge! To this purpose we have implemented ``distancePointSegment(x,y,xA,yA,xB,yB)`` in ``Utils/Geometry.js``

### ``circles_radii(tiling)``

Computes the radius of the inscribed and circumscribed circles of the entire tiling (all tiles).
The former is an upper bound on the _outer radius_, and the latter is an upper bound on the _inner radius_.

The annoying part of this is to recover which edges of border tiles are on the border of the tiling, in order to compute the inscribed circle (see [Technical considerations](https://github.com/huacayacauh/JS-Sandpile/wiki/Roundness#Technical-considerations)). Once ``borderEdges`` contains the pairs of pairs of coordinates corresponding to tile edges on the border of the tiling, its just:

```javascript
  let borderEdgeDistances = borderEdges.map(e => distancePointSegment(0,0,e[0][0],e[0][1],e[1][0],e[1][1]));
  let inscribed = Math.min(...borderEdgeDistances);

  let borderDistances = borderEdges.flat(1).map(b => distance(0,0,b[0],b[1]));
  let circumscribed = Math.max(...borderDistances);
```

### ``makeRoundnessFile(tiling)``

TODO

### Global variables

// computed once
var borderTiles = null; // tiles touching the border, ids only
var smallestDistancedict = null; // smallest distance of each tile to (0,0)
var biggestDistancedict = null; // biggest distance of each tile to (0,0)
var inscribedCircleRadius = 0; // radius of inscribed circle
var circumscribedCircleRadius = 0; // radius of circumscribed circle

// updated at each step
var innerTiles_touches_border = true; // get_roundness is separated into two phases according to this
var innerTiles_touches_border_previous = true; // to log phase transitions only once
var outerTiles = null; // tiles at max-stable connected to the border, ids only
var frontierTiles = null; // outerTiles having a neighbor in innerTiles (used in phase 2 only)

### ``Tiling.get_roundness()``

TODO
