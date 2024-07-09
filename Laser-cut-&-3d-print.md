# Laser cut: How to use

1. In the **Tilings selection** panel choose a ``Laser-cut`` tiling,
so far one of:  
   * Penrose P2 (kite-dart),
   * Penrose P3 (rhomb).
2. Tweak parameters to your needs and click ``Make tiling``
(default should look fine).
   * ``Width`` and ``Height`` to crop.
   ```
   IMPORTANT: Penrose tile sides are 1 and 1.618 units long,
      and you may choose ``Iteration`` big enough to fill this
      (Penrose tilings have a symmetry of order four: iterations n and n+4 will look the same).
   BUT: svg generation scales up distances by a hardcoded factor 10.
   ```
   * ``Knotch width`` is more or less the knotch size.
3. In the **Import/Export** panel click ``Export to SVG for laser cut``.

You get a ``.svg`` file with tile sides and knotches as svg _black_ ``line`` markups,
and engravings ellipses as _red_ ``path`` markups (tricky format).
Hopefuly all this without repetition, to avoid laser-cutting twice the same curve.

To laser-cut the ``.svg``, in **Inkscape**, you may:

1. convert svg ``lines`` to svg ``path``: select all then menu Path > Object to Path,
2. ungroup the svg objects: select all then menu Object > Ungroup.

Then exporting to ``.dxf`` gives the expected color layers in **RDCam**.

# Laser cut: How it works

There is basically one dedicated tiling generation function per tiling to laser-cut, which:

1. generates the Array of tiles,
2. add engravings (generate coordinates from ``Tile.bounds``),
3. add knotches (generate new ``Tile.bounds`` for each tile).

It is important to add engravings before knotches, because the latter messes up all ``Tile.bounds``.

More technical details:

* There are many available **GUI Parameters**, see ``JS-Sandpile.html`` section ``<!-- laser cut controls -->``.
* In ``js/Utlis/Knotch.js`` there are primitives to construct knotchs,
  for each there is a function to draw only the knotch between two points (it scales automaticaly),
  and two functions Male/Female to draw a segment incorporating the knotch
  of a given size in [0,1] at a given position in [0,1] (fractions of the segment):  
   * **Claw**
   * **Trapezoid**
* The engravings are saved in two **global state variables** (cleared before calling the tiling generation function):
   * ``engravingLines``: Array of ``[Ax,Ay,Bx,By]``.
   * ``engravingArcs``: Array of ``[center-x, center-y, radius, start-angle-x, start-angle-y, end-angle-x, end-angle-y]`` (start and end bounds defining the angle are given counterclockwise; note that they do not define the endpoints of the arc (which are computed from radius)).
* engravings are processed by the ``Tiling`` constructor as ``EllipseCurve`` objects for ``THREE.js``
  (the Array ``Tiling.engravings`` of objects is then added to ``app.scene`` by ``drawTiling()`` (in ``js/app.js``)
* In ``js/Feature/ImportExport.js`` the function ``tilingToSvgLaserCut(sandpile)`` does the following:  
   1. remove doublons in the list of tile segments (adjacent tiles share an edge...), hopefuly in time _O(n log n)_,
   2. generate tile segments as **SVG** ``line`` markups,
   3. generate engraving lines as **SVG** ``line`` markups,
   4. generate engraving arcs as **SVG** ``path M A`` markups
   (the format is awful, see [the documentation](https://www.w3.org/TR/SVG/paths.html#PathDataEllipticalArcCommands)).

# 3d print: How to use

JS-Sandpile has a feature to export a tiling to 3d print it, as a kind of pencil ruler.

1. Set (mm for 1 unit, usually tilings have unit/golden side length) the ``Side length``, ``Side width``, ``Height`` and ``Hole radius`` (hole for you pencil to mark tile bounds), then click ``Export to openscad for 3d print``. You get a ``.scad`` file.
2. Open your ``.scad`` file with OpenSCAD. You may need to set ``parameters > advanced > turn off rendering at`` to a greater value, then render the model (``F6``, it takes around 10 minutes for 100 tiles...) and export it to ``.stl``.
3. Slice and print.

# Note on Penrose P0 implementation

* Global variable ``roundedCorners`` for the segments (with angles) corresponding to rounded corners to be replaced at svg creation.
* In ``PenroseP0-splitP2P3.js`` the tiles are named according to the following picture:   
  ![](https://github.com/huacayacauh/JS-Sandpile/blob/master/files/P0-design.jpg)  
  Arrows are cut along red marks, pairs of tiles are designed to be glued together so that flipping gives fat1 <-> fat2 and thin1 <-> thin2.