## Motion equations

The vector of phonon motion is given by:

$x = sin(\theta)·abs(cos(\phi))$

$y = cos(\theta)·abs(cos(\phi))$

$z = sin(\phi)$

where $\theta$ is the angle between the projection to _x-y_ plane and _y_-axis, and $\phi$ is the angle to the horizontal plane. Thus, phonon moves step-by-step, using `move()` function, in the assigned direction according to the following equations:

$\Delta x = sin(\theta)·abs(cos(\phi))·speed·timestep$

$\Delta y = cos(\theta)·abs(cos(\phi))·speed·timestep$

$\Delta z = sin(\phi)·speed·timestep$


## Angles to the walls

At each collision with walls, we calculate the angle between the phonon motion vector and the normal vectors to the walls of different kinds:

**Horizontal wall**

$\alpha = arccos(cos(\phi)·cos(\theta))$

**Vertical wall**

$\alpha = arccos(cos(\phi)*sin(abs(\theta)))$

**Inclined wall of the triangle**

For triangle facing up

$\alpha = arccos(cos(\phi)·cos(\theta+sign(x-x_0)·(\pi/2-\beta)))$

For triangle facing down

$\alpha = arccos(cos(\phi)·cos(\theta-sign(x-x_0)·(\pi/2-\beta)))$

where $\beta$ is the half-angle of the tip of the triangle, and $sign(x-x_0)$ shows from which side phonon strike the triangle.

**Wall of the circular hole**

$\alpha = arccos(cos(\phi)·cos(\theta+sign(y-y_0)·\theta_{tangent}))$

where 

$\theta_{tangent} = arctan((x-y_0)/(y-y)0))$

is the normal to the surface of the circle, with $x_0$ and $y_0$ as circle center coordinates.

## Specular scattering probablibity

Then, specular scattering probability, determined by Soffer's equation: 

$p = exp(-16 \pi ^2 \sigma^2 cos^2(\alpha) / \lambda ^2)$

where $p$ is the specularity probability (number between zero and one), $\sigma$ is the surface roughness, $\alpha$ is the angle to the surface, and $\lambda$ is the wavelength of the phonon.