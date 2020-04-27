Some of our tilings are generated using the **_cut and project_** method, implemented via the dual **_multigrid_** method.
See ``js/TilingPresets/CutAndProjectViaMultigrid.js``, translated from a great [sagemath/python](https://www.sagemath.org/) code by [Thomas Fernique](https://lipn.univ-paris13.fr/~fernique/). Many thanks to him!

## References

* [Thomas Fernique](https://lipn.univ-paris13.fr/~fernique/) will soon release a document (in French) describing the method, it will be linked here as soon as available.
* [Cut and project method](https://en.wikipedia.org/wiki/Aperiodic_tiling#Cut-and-project_method) on wikiepdia.
* [Cut and project](https://tilings.math.uni-bielefeld.de/glossary/cut-and-project/) on the Tilings Encyclopedia.
* Some [detailed notes](http://www.gregegan.net/APPLETS/12/deBruijnNotes.html) by Greg Egan.

## Short description of the implementation

``n -> d``: cut an ``n``-dimensional grid and project on a ``d``-dimensional hyperplane.

Some functions, especially ``draw2``, work only when you project on a two-dimensional plane (``d=2``).
Anyway, we do not intend to implement sandpiles on non-two-dimensional tilings...

#### 1. ``generators_to_grid(G)``

Computes the multigrid directions, as lines of the resulting matrix (Array of Array), from Grassmannian coordinates of the tiling slope.

#### 2. ``dual2(V,S,k)``

Constructs tiling dual of the multigrid, from
* ``V``: a n times d matrix (Array of Array) whose lines give the directions
* ``S``: an Array of length n giving the shifts
* ``k``: an integer bounding the absolute value of indices considered for each family of hyperplane  

Returns _tiles information_ as an Array of elements ``[[i,j],[k1,k2,...,kn]]``
with ``[i,j]`` the rhomb type and ``kl`` the index in the ``l``-th direction
i.e., number of lines of type ``l`` before the intersection

#### 3. Crop

``cropconnected(tiles_info)`` crops the tiling to the connected component of tile at position ``[0]^n`` (as given by _tiles information_).

**Obsolete:** ``cropn(tiles_info,xmax)`` crops the tiling (as _tiles information_) in order to keep only tiles living within the hypercube ``[-xmax,xmax]^n``. This is not exact, because it considers the second element of _tiles informaion_ Array as the tile coordinates, however this is the number of multigrid lines (in each of the ``n`` directions) before the intersection.

#### 4. ``draw2(directions,tiles_info)``

Returns an Array of ``Tile`` Objects corresponding to the projection of tiles information provided in ``tiles_info``,
with ``directions`` the ``n`` directions of the drawing, intended to be an Array of ``n`` couples because we expect ``d=2`` (usually, this also corresponds to the first argument passed to ``dual2``).

#### 5. Neighbor discovery

We use ``findNeighbors`` from the [Substitution API](https://github.com/huacayacauh/JS-Sandpile/wiki/Substitution-API#6-optional-non-local-neighbors)

#### 6. Decorate tiles

Based on the rhomb type (first element of _tiles information_) we decorate ``Tile``s by setting some ``.sand`` value.