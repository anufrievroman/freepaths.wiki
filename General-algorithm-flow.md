The algorithm runs the simulations step-by-step and phonon-by-phonon. 
For each phonon of all phonons (*number_of_phonons*), sequentially, the algorithm calculate trajectory step-by-step, with a timestep (*timestep*) and for as many timesteps as required for the phonon to reach the cold side or until a maximum number of timesteps (*number_of_timesteps*) is reached.

![screenshot](https://raw.githubusercontent.com/anufrievroman/Monte-Carlo/master/screenshot.png)

## Initialization

At the beginning of time, each phonon is generated at the hot side.
At the this moment, each phonon is assigned a frequency (wavelength) in the *phonon_properties_assignment()* function and random direction in the *initialization()* function.
The frequency is assigned according to the Plank distribution of phonon frequencies at this temperature (*T*).
See the picture above for the example of the Plank distribution function.
From the assigned frequency, algorithm determines the phonon group velocity (*speed*) from the phonon dispersion in the given material (*bulk_phonon_dispersion()* function). 

The phonon starts moving step-by-step, using *move()* function, in the assigned direction according to the following equations:

    x += sin(theta)·abs(cos(phi))·speed·timestep

    y += cos(theta)·abs(cos(phi))·speed·timestep

    z += sin(phi)·speed·timestep

where _theta_ is the angle between the projection to _x-y_ plane and _y_-axis, and _phi_ is the angle to the horizontal plane.

## Scattering on boundaries

At each time step, algorithm checks if phonon crossed any of the boundaries (*surface_scattering()* function). The boundaries include top and bottom of the simulation box (set by *thickness*), left and right walls (set by *width*), or walls of the holes or pillars (set by *hole_coordinates* and *hole_shapes* arrays).
If the boundary is crossed, the corresponding function (called *scattering_on_...()*) calculates at which angle _a_ phonon hits the boundary. See the [Equations](https://github.com/anufrievroman/Monte-Carlo/wiki/Equations) page for details of this calculation.
Then, algorithm calculates the specular scattering probability, determined by Soffer's equation: 

    p = exp(-16·pi²·r²·cos²(a) / l²)

where _p_ is the specularity probability (number between zero and one), _r_ is the surface roughness (set in *parameters.py*), _a_ is the angle to the surface, and _l_ is the wavelength of the phonon (assigned at the beginning).
Then the algorithm draws a random number between zero and one.
If the number is greater than _p_ than the scattering is diffuse, otherwise specular.
If the scattering is specular, the phonon is reflected elastically, from the surface.
If the scattering is diffuse, the phonon is reflected in a random direction, but using the [Lambert cosine distribution](https://en.wikipedia.org/wiki/Lambert's_cosine_law) of probability.
After the scattering, phonon continues the movement and keeps moving and being scattered until it either reaches the cold side, or returns to the hot side (*reinitialization()* function), or time of the simulation for each phonon (*timestep·number_of_timesteps*) is over.

## Internal scattering
Beside the surface scattering, phonon can also experience [internal scattering](https://en.wikipedia.org/wiki/Phonon_scattering) (*internal_scattering()* function). The internal scattering means all scattering processes like impurity scattering, phonon-phonon scattering (including Normal and Umklapp scatterings).
In the simulation, this kind of scattering programmed to occur when certain time (relaxation time) passed since last scattering of any kind.
In other words, if phonon runs for too long without any scatterings, it's getting more and more likely to be scattered due to phonon-phonon process.
The relaxation time is calculated depending on the phonon frequency, temperature, and polarization (*internal_scattering_time_calculation()* function. For details, see the function and references there.

## Distributions and statistics
Once the simulation (*run_one_phonon()* function) is over for a given phonon, *main()* function collects all the phonon properties (frequency, speed, path etc), it's entrance and exit angles, and other results and stores it in files. Then, the process repeats for as many phonons as set in *parameters.py*.
After simulations for all phonons is done, the algorithm calculates various distributions and statistical facts about the simulation (functions called *..._calculation()*).
For example, it calculates phonon spectrum at the beginning, phonon trajectories, phonon exit angle distribution, group velocities (speed of phonons) etc..
The examples of the distribution are shown above in the picture.
Then it outputs all this information into the graphs and into .csv files (functions called *output_...()*).
