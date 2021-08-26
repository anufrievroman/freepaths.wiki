### Motion equations

The vector of phonon motion is given by:

    x = sin(theta)·abs(cos(phi))

    y = cos(theta)·abs(cos(phi))

    z = sin(phi)

where _theta_ is the angle between the projection to _x-y_ plane and _y_-axis, and _phi_ is the angle to the horizontal plane. Thus, phonon moves step-by-step, using *move()* function, in the assigned direction according to the following equations:

    x += sin(theta)·abs(cos(phi))·speed·timestep

    y += cos(theta)·abs(cos(phi))·speed·timestep

    z += sin(phi)·speed·timestep


### Angles to the walls

At each collision with walls, we calculate the angle between the phonon motion vector and the normal vectors to the walls of different kinds:

**Horizontal wall**

    a = arccos(cos(phi)·cos(theta))

**Vertical wall**

    a = arccos(cos(phi)*sin(abs(theta)))

**Inclined wall of the triangle**

For triangle facing up

    a = arccos(cos(phi)·cos(theta+sign(x-x0)·(pi/2-beta))) 

For triangle facing down

    a = arccos(cos(phi)·cos(theta-sign(x-x0)·(pi/2-beta))) 

where _beta_ is the half-angle of the tip of the triangle, and _sign(x-x0)_ shows from which side phonon strike the triangle.

**Wall of the circular hole**

    a = arccos(cos(phi)·cos(theta+sign(y-y0)·tangent_theta))

where 

    tangent_theta = arctan((x-y0)/(y-y0))

is the normal to the surface of the circle, with _x0_ and _y0_ as circle center coordinates.
