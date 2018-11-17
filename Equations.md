### Motion equations

The vector of phonon motion is given by:

_x=sin(theta)*abs(cos(phi))_

_y=cos(theta)*abs(cos(phi))_

_z=sin(phi)_

where _theta_ is the angle between the projection to _x-y_ plane and _y_-axis, and _phi_ is the angle to the horizontal plane.

### Angles to the walls

At each collision with walls, we calculate the angle between the phonon motion vector and the normal vectors to the walls of different kinds:

**Horizontal wall**

_a=arccos(cos(phi)*cos(theta))_

**Vertical wall**

_a=arccos(cos(phi)*sin(abs(theta)))_

**Inclined wall of the triangle**

_a=arccos(cos(phi)*cos(theta+sign(x-x0)*(pi/2-beta)))_ for triangle facing up

_a=arccos(cos(phi)*cos(theta-sign(x-x0)*(pi/2-beta)))_ for triangle facing down

where _beta_ is the half-angle of the tip of the triangle, and _sign(x-x0)_ shows from which side phonon strike the triangle.

**Wall of the circular hole**

_a=arccos(cos(phi)*cos(theta+sign(y-y0)*tangent_theta))_

where _tangent_theta=arctan((x-y0)/(y-y0))_ is the normal to the surface of the circle, with _x0_ and _y0_ as circle center coordinates.
