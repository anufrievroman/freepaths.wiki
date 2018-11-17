## Making your own structures
**Positioning of the objects**

The positions of holes and pillars (i.e. their lattices) are determined in the _hole_positioning()_ and _pillar_positioning()_ functions. These functions place holes or pillars in _x-y_ space, depending on the chosen value of the _lattice_type_ parameter, and returns coordinates of the hole or pillars centers and changes in their diameter (if any). In the _hole_coordinates_ array (Nx3), column 0 contains _x_-coordinates and column 1 contains _y_-coordinates. 

Moreover, column 2 contains the correction of the size. For example, 0 is no correction, 1 means the hole will be +100% larger, -0.5 means 50% smaller.

To make your own lattice, create a new _if_ in the _hole_positioning()_ function and fill the _hole_coordinates_ array as you like. You can write a function, like in other lattices, or simply fill it with explicit values.

**Hole shapes**

The holes can be of different shapes e.g. circular, rectangular or triangular. One structure can contain holes of different shapes, thus one can simulate complicated geometries. The holes can overlap. The shapes of holes are determined by the _hole_shapes_ list which is coded in _hole_positioning()_ function. Simply fill the list with words 'circle', 'rectangle, or 'triangle' so that the element number corresponded to the number of the hole in the _hole_coordinates_ array. To make all holes of the same shape, simply fill the array, fow example, as:

_hole_shapes=['triangle_down' for x in range(hole_coordinates.shape[0])]_