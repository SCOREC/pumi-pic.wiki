Questions to Tim

Many questions are overlapping.

Are imputrities initialized uniformly along the boundary (on or close to wall) of plasma ?.

Do the simulation life of a particle starts as neutral (created at or near the walls) and eventually getting ionized and finally coming to stop (by adhering to surface ) or some of them continue moving (considering number of time steps handled in a typical simulation) ?.

Do the impurities  move randomly toward (1) the core plasma radially inwards, (2) parallel to magnetic field, as well as (3) walls ?. Is there any preferred direction due to various forces ?.

Is there any preferred direction for ionized particles ?.

How far (fraction of radial distance from wall to the core axis) the neutrals move, on the average, towards core plasma ?.  

What is the mean free path of neutrals ?. Is (typical) maximum free path too large compared to mean ?.

Do the ionized particles move towards wall in any prefered way ?. Is flux surface important ?.

On the average how far a particle move in toroidal (angle or distance) and poloidal directions in a simulation course ?. 

Considering the above entire course, which is the most probable total direction of motion of the impurities ?. Toroidal (along net magnetic field) or poloidal ?. Is there shift in it after ionization ?.

Are neutrals and ions treated in different time steps ?. I assume it is the case for distance.

Are different species treated in different time steps ?.

Do we need to track them within material wall ?.  

Do we need to track the electrons (produced by neutrals upon ionization) ?.

***

### How GITR works
**Particle Initialization**

Tracer particles initialized to each point in a grid of connection length intervals. The connection length values are pre-computed and used in the core calculation.

**Pre-computing Connection Length**

In order to trace the field lines (and the length along them), this algorithm launches two particles from each grid point. One going along the field in the positive direction, one going along the field in the negative direction. This allows us to sum the two paths in order to get the total Bfield connection length. The variable noIntersection nodes is an array which stores information (0 or 1) that says if the tracer particle launched from a particular node or grid point has intersected a **surface**. This field line trace iteration for particles is a pre-computation of magnetic connection length that will be used in the core calculation. It does make use of the particles and Boundary classes and is therefore very similar to the impurity particle tracking calculation.

**Particle Move (Boris Move)**

This is done by the integration of the Lorentz equation of motion. 


**Boundary Crossing**

For either a 2D or 3D geometry the last particle step is examined to see if a boundary was crossed. If a boundary is crossed, the position of intersection is calculated. If a boundary is not crossed, the position is then updated.

Boundary_init uses the background plasma profiles and B-field to generate some values that can later be utilized to move particles. For example if a particle is near a boundary, it can use the debyLength to approximate a local E field force. Surfaces is a structure that should be update during the main loop. It is a new idea/implementation that is not complete. These objects should be responsible for storing data on the flux to specified surfaces.

**Presheath Efield**

This can be either an input profile, or an analytic calculation


***

### Fields
These are the fields used in GITR
* Background Plasma profile
* E field
* B field
* Flow Velocity
* Temperature
* Density
* Diffusion Coefficient






