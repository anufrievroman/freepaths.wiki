### Positioning of holes or pillars

To place holes (pillars) in the structure, user needs to fill the `hole_coordinates` (`pillar_coordinates`) array (N×3), in which column 0 contains _x_-coordinates and column 1 contains _y_-coordinates. 
Moreover, column 2 contains the correction of the size. For example, 0 is no correction, 1 means the hole will be +100% larger, -0.5 means 50% smaller.


### Hole shapes

The holes can be of different shapes e.g. circular, rectangular or triangular. One structure can contain holes of different shapes, thus one can simulate complicated geometries. The holes can overlap. The shapes of holes are determined by the `hole_shapes` list which also must be provided in the input file. Simply fill the list with words 'circle', 'rectangle, or 'triangle' so that the element number corresponded to the number of the hole in the `hole_coordinates` array. To make all holes of the same shape, simply fill the array, for example, as:

`hole_shapes = ['circle' for x in range(hole_coordinates.shape[0])]`

Note that pillars can only be circular, so they do not require any `pillar_shapes` array.

See the `examples` folder for more concrete examples of hole array creation.