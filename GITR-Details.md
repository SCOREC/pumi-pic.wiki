### Moved from uGITR Design

**Mesh** 
* Domain extended into material wall ?.
* Do the entire 360 degree mesh needed ?
* Mesh distributed based on overall particle path. The distribution may be done starting from boundary (highest concentration of impurities). The division (need not be equal) can be done based on the impurity profile towards core plasma. How far a single push can move particle ?.
* Need a 3D mesh to start (?). 
* Pre-compute tags on surface elements for boundary cross checking.

**Fields and Plasma Profile**
* Load Fields (listed below) into the mesh.
* Initialize impurity species along the surface of wall ?. In GITR they are done at intervals of connection length. Need to check if this is for convenience or any localization to diverter/limiter structure is assumed. 
* 3D fields from hPIC needed. Other fields (SOLPS) should be available in GITR website. These can be used by interpolating to mesh points.

**Particle Push**
* By Boris move. Integration of the Lorentz equation of motion (ODE), part of impurity transport equation. (Impurity particles follow helical path).

**Boundary Crossing**
* Need to develop method to check if boundary is crossed, using adjacency search method. Fine steps needed for regions where fields vary rapidly. This can be done using geometric information of the mesh. This method is to be called for each particle step, after push.
* If boundary is crossed, this location is to be calculated stored ( in particle data). If crossed, tracking this particle is stopped (to be checked). Output : impact energy, angle, flux
* Any other steps (to be checked).

**Impurity source**
Sputtering model (F-TRIDYN) for energy and angle of impurity particles.

***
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

### Input 
(from SOLPS, hPIC)
* Impurity Particles (Z, amu, nSpecies, ionization, recombination data)
* Bfield
* EField (in 3D distance to surface not useful)
* Geometry:
  gitr and sheath
* connection Length:
  positions, nTraceSteps, radial step.
* Background Plasma Profiles (temperature, density, flow velocity)
  Boundary.h: Z, amu, flux are stored in boundary elements, and used to calculate debyeLength, Larmour radius and flux, upon boundary init (boundaryInit.h). Also used in coulombCollisions. Surface Parallel and normal also calculated here.

### Output
* Surface model: Energies, angles, gross Deposition, gross Erosion (of surface), Sputtering Yield, surface Numbers, sumParticlesStrike, sumWeightStrike
* Particle tracks: x, y, z; vx, vy, vz; charge, weight; hitWall, weight, histories 
* Spectroscopy: store and write energy in bins gridX_bins, gridZ_bins

[Output Processing Script](https://github.com/ORNL-Fusion/GITR/blob/master/python/gitr.py)
***

Questions to Tim

Many questions are overlapping.

Are imputrities initialized uniformly along the boundary (on or close to wall) of plasma ?.

Do the impurities  move randomly toward (1) the core plasma radially inwards, (2) parallel to magnetic field, as well as (3) walls ?. Is there any preferred direction at any stage of particles ?.

How far the particles move in a single push, on the average (and maximum)?.

Do the ionized particles move towards wall in any prefered way ?. Is flux surface important ?.

Are different species treated in different time steps ?.

Do we need to track them within material wall ?.  

Do we need to track the electrons (produced by neutrals upon ionization) ?.

***

### How GITR works

[InputConfiguration File](https://github.com/ORNL-Fusion/GITR/blob/master/examples/hackathonBenchmark/gitrInput.cfg)

[Geometry configuration](https://github.com/ORNL-Fusion/GITR/blob/master/examples/hackathonBenchmark/gitrGeometry.cfg)

**Particle Initialization**

Tracer particles initialized to each point in a grid of connection length intervals. The connection length values are pre-computed and used in the core calculation.

**Pre-computing Connection Length**

In order to trace the field lines (and the length along them), this algorithm launches two particles from each grid point. One going along the field in the positive direction, one going along the field in the negative direction. This allows us to sum the two paths in order to get the total Bfield connection length. The variable noIntersection nodes is an array which stores information (0 or 1) that says if the tracer particle launched from a particular node or grid point has intersected a **surface**. This field line trace iteration for particles is a pre-computation of magnetic connection length that will be used in the core calculation. It does make use of the particles and Boundary classes and is therefore very similar to the impurity particle tracking calculation.

**Particle Move (Boris Move) [here](https://github.com/ORNL-Fusion/GITR/blob/master/include/boris.h#L735)**

This is done by the integration of the Lorentz equation of motion. 


**Boundary Crossing [here](https://github.com/ORNL-Fusion/GITR/blob/master/include/geometryCheck.h#L57)**

For either a 2D or 3D geometry the last particle step is examined to see if a boundary was crossed. If a boundary is crossed, the position of intersection is calculated. If a boundary is not crossed, the position is then updated.

Boundary_init uses the background plasma profiles and B-field to generate some values that can later be utilized to move particles. For example if a particle is near a boundary, it can use the debyLength to approximate a local E field force. Surfaces is a structure that should be update during the main loop. It is a new idea/implementation that is not complete. These objects should be responsible for storing data on the flux to specified surfaces.

**Presheath Efield**

This can be either an input profile, or an analytic calculation. 3D representation of the background
fields on a uniform grid while resolving the short spatial scales near the wall would preclude single node simulation (> 100 GB). An analytic form used for the sheath based on **distance-to-surface**.

***

The fusion GITR web site : https://github.com/ORNL-Fusion/GITR