# Monte Carlo
This Monte Carlo code simulates phonon transport in various 3D nano-structures by tracing trajectories of phonon quasi-particles and analysing statistical behavior of phonon gas.

## About
This code was developed in 2018 in The University of Tokyo by Roman Anufriev. 
If you have some questions contact anufriev.roman@protonmail.com

## To run the simulations
This code is written in python 2.7. To run the code, you need several additional libraries, so it is best to install Anaconda package (anaconda.com), which includes all required libraries and the Spyder editor. Open the Spyder editor and simply run the code there.

## Simulation modes
There are two main simulation modes: 
Mode 1 is to simulate phonon trajectories mostly at low temperatures. To run the code in this mode you should use main1() function.
Mode 2 is to calculate the thermal conductivity using Callaway-Holland approximation and mean free path obtain using this simulation. To run the code in this mode you should use main2() function.

