## Structure of uGITR
**Input**
* Fields
  * 2D axisymmetric currently (e.g, SOLPS) (and 3D in future based on LLNL codes). Interpolated on 2D structured, cartesian ?. (We may not need to interpolate this on 3D mesh).
  * Keep this field data copy on each core ?. 
* Geometry
  * Source of full 3D geometry (assuming it has asymmetry about the azimuthal direction).
  * Any inconsistencies in 2D axisymmetric and full 3D geometries. (Separate issue on inconsistency due to mesh approximation used in 2D axisymmetric field solve and 3D mesh for particle tracking).
* Physics inputs ?
* Particle Initialization ?

**Major Operation**
* Particle Push
  * Requires fields at particle location 
  * Requires check with geometry to detect intersection/deposition.
  * Requires "normal" distance for special physics (near the walls).

**Outputs**
* Flux of impurity particles through boundary surfaces and may also through "material" surfaces (e.g, magnetic flux surfaces as in XGC).


***
Details
***
NOTE: The following is based on my understanding, which is evolving.

**Mesh** 
* Domain extended into material wall ?.
* Pre-compute tags on surface elements for boundary cross checking.
* Mesh loaded serially for distributing.
* Not the entire 360 degree needed, a portion (angular) may work. This depends on the particle movement.
* Mesh distributed based on overall particle path. The distribution may be done starting from boundary (highest concentration of impurities). The division (need not be equal) can be done based on the impurity profile towards core plasma, but considering the number of particle steps to be contained in a rank. Since neutrals may move large distance (to other ranks) in a push, reducing communication means more volume of mesh within a rank. 
* Need a 3D mesh to start (?). 

**Fields and Plasma Profile**
* Load Fields (listed below) into the mesh. Some calculations done to enable checking surface crossing.  
* Initialize impurity species along the surface of wall. In GITR they are done at intervals of connection length. Need to check if this is for convenience or any localization to limiter structure is assumed. In 3D it can be done over 2D wall surface.
* Fields are available in GITR website. These can be used by interpolating to mesh points, to start with. ( Need to look into the details and ask Tim (later)).  

**Particle Push**
* By Boris move. Integration of the Lorentz equation of motion (ODE), part of impurity transport equation. (Impurity particles follow helical path).

**Boundary Crossing**
* Need to develop method to check if boundary is crossed, using adjacency search method. Fine steps needed for regions where fields vary rapidly. This can be done using geometric information of the mesh. This method is to be called for each particle step, after push.
* If boundary is crossed, this location is to be calculated stored ( in particle data). If crossed, tracking this particle is stopped (to be checked). Output : impact energy, angle, flux
* Any other steps (to be checked).

**Impurity source**
Sputtering model (F-TRIDYN) for energy and angle of impurity particles.

***
**Input (from SOLPS, hPIC)**
* Impurity Particles (ionization, recombination data)
* Surface Model
* Flux surfaces (?)
* Background Plasma Profiles (temp, density, flow, flux)
* Connection Length
* Time step 
( dt = 1E-7;  nPtsPerGyroOrbit = 10000.0; ionization_nDtPerApply = 1; collision_nDtPerApply = 5; nT = 1000000;)


### Fields
These are the fields used in GITR
* Background Plasma profile (atomic number, mass, density, temp. etc)
* E field
* B field
* Flow Velocity
* Temperature
* Density
* Diffusion Coefficient

[impurity tracks](https://github.com/SCOREC/uGITR/blob/master/impurity.png)


***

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

This can be either an input profile, or an analytic calculation. 3D representation of the background
fields on a uniform grid while resolving the short spatial scales near the wall would preclude single node simulation (> 100 GB). An analytic form used for the sheath based on **distance-to-surface**.


***

#### My understanding 
Neutrals are assumed to move randomly ( don't know if thermal or pressure gradient favors any direction). Assuming neutrals get ionized fast, most of the time particles will be charged. Charged particles move toroidally, with a small outward drift motion towards the wall. Actual location may not be wall. There are scrape off layer (SOL) and limitters, but may not be relevant now.

The fusion GITR web site : https://github.com/ORNL-Fusion/GITR
