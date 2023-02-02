### Examples and defaults
In the [examples](https://github.com/anufrievroman/freepaths/tree/master/examples) folder, you'll find several typical input files. Also, in the file [default_config.py](https://github.com/anufrievroman/freepaths/blob/master/freepaths/default_config.py), you'll find all possible config values that can be used in the input file. Some of them are linked, so that for example if you set `INCLUDE_HOLES = True`, you must also provide various hole-related parameters. If some parameters are not provided, they'll be taken from the [default config](https://github.com/anufrievroman/freepaths/blob/master/freepaths/default_config.py). If you input a non-existent parameter, it will be ignored, not error will be raised, so double-check the parameters.

To begin, you can start with a simple set of most basic parameters, for example:
```
OUTPUT_FOLDER_NAME             = "Simple example"
NUMBER_OF_PHONONS              = 500
NUMBER_OF_TIMESTEPS            = 60000
TIMESTEP                       = 2e-12
T                              = 4
THICKNESS                      = 150e-9
WIDTH                          = 500e-9
LENGTH                         = 2200e-9
```

### Positioning holes and pillars

To place holes or pillars in the structure, user needs set `INCLUDE_HOLES = True` or `INCLUDE_PILLARS = True` and fill the `HOLE_COORDINATES` or `PILLAR_COORDINATES` array (N×3), in which column 0 contains _x_-coordinates and column 1 contains _y_-coordinates. 
Also, column 2 contains the correction of the size. For example, 0 is no correction, 1 means the hole will be +100% larger, -0.5 means 50% smaller etc. For example, following code will create a 5x6 square lattice of circular holes:

```
# Hole array parameters [m]:
INCLUDE_HOLES                  = True
CIRCULAR_HOLE_DIAMETER         = 200e-9
PERIOD_X                       = 300e-9
PERIOD_Y                       = 300e-9

# Lattice of holes:
FIRST_HOLE_COORDINATE = 300e-9
NUMBER_OF_PERIODS_X = 5
NUMBER_OF_PERIODS_Y = 6
HOLE_COORDINATES = np.zeros((NUMBER_OF_PERIODS_X * NUMBER_OF_PERIODS_Y, 3))
HOLE_SHAPES = ['circle' for x in range(HOLE_COORDINATES.shape[0])]
hole_number = 0
for i in range(NUMBER_OF_PERIODS_Y):
    for j in range(NUMBER_OF_PERIODS_X):
        HOLE_COORDINATES[hole_number, 0] = -(NUMBER_OF_PERIODS_X - 1) * PERIOD_X / 2 + j * PERIOD_X
        HOLE_COORDINATES[hole_number, 1] = FIRST_HOLE_COORDINATE + i * PERIOD_Y
        HOLE_COORDINATES[hole_number, 2] = 0
        hole_number += 1
```




### Hole shapes

The holes can be of different shapes e.g. circular, rectangular or triangular. One structure can contain holes of different shapes, thus one can simulate complicated geometries. The holes can overlap. The shapes of holes are determined by the `HOLE_SHAPES` list which also must be provided in the input file. Simply fill the list with words 'circle', 'rectangle, or 'triangle' so that the element number corresponded to the number of the hole in the `hole_coordinates` array. To make all holes of the same shape, simply fill the array, for example, as:

```
HOLE_SHAPES = ['circle' for x in range(HOLE_COORDINATES.shape[0])]
```

However, for now, pillars can only be circular, so they do not require any `PILLAR_SHAPES` array.

See the [examples](https://github.com/anufrievroman/freepaths/tree/master/examples) folder for more concrete examples of hole array creation.