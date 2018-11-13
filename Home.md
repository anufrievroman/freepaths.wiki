# Monte Carlo
This Monte Carlo code simulates phonon transport in various 3D nano-structures by tracing trajectories of phonon quasi-particles and analysing statistical behavior of phonon gas.

## About
This code was developed in 2018 in The University of Tokyo by Roman Anufriev. 
If you have some questions, contact anufriev.roman@protonmail.com

## To run the code
This code is written in python 2.7. To run simulations, you need several additional libraries, so it is best to install Anaconda package (anaconda.com), which includes all required libraries and the Spyder editor. Open the Spyder editor and simply run the code there.

## Simulation modes
There are two main simulation modes: 
Mode 1 is to simulate phonon trajectories mostly at low temperatures. To run the code in this mode you should use main1() function.
Mode 2 is to calculate the thermal conductivity using Callaway-Holland approximation and mean free path obtain using this simulation. To run the code in this mode you should use main2() function...

## How to make your own lattice
The positions of holes and pillars (i.e. their lattices) are determined in the _hole_positioning()_ and _pillar_positioning()_ functions. These functions place holes in space, depending on the chosen value of the _lattice_type_ parameter, and returns coordinates of the hole or pillars centers and changes in their diameter (if any). In the _hole_coordinates_ array (Nx3), column 0 is X, column 1 is Y, column 2 is correction of the size, i.e. 0 is no correction, 1 means the hole will be +100% larger, -0.5 means 50% smaller.
To make your own lattice, create a new _if_ in the _hole_positioning()_ function and fill the _hole_coordinates_ array as you like. You can write a function, like in other lattices, or simply fill it with explicit values.

## Hole shapes
The holes can be of different shapes e.g. circular, rectangular or triangular. One structure can contain holes of different shapes, thus one can simulate pretty complicated geometries. The holes can overlap. The shapes of holes are determined by the _hole_shapes_ list which is coded in _hole_positioning()_ function. Simply fill the list with words 'circle', 'rectangle, or 'triangle' so that the element number corresponded to the number of the hole in the _hole_coordinates_ array.