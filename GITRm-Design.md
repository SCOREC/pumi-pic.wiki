### Adjacency Search 
[code here](https://github.com/kumargp/GITRm/blob/dev/pumipic/pumipic.cc#L260)
1. Start with current element, either by a mesh iteration, or looping on stored element handles
2. Retrieve coordinates of the vertices of the current element, unless it is stored
3. Use destination location and the coordinates from (2) to calculate volume of 3 sub-tetrahedrons. [code here](https://github.com/kumargp/GITRm/blob/dev/pumipic/pumipic.cc#L19)

4. If any of them in (3) is negative, break out. This replaces finding the most negative one. (optimization to be done). Repeat (2) to (4) using the next element ID from stored adjacency data [calculated](https://github.com/kumargp/GITRm/blob/dev/pumipic/pumipic.cc#L177) using [mesh storage](https://github.com/kumargp/GITRm/blob/dev/pumipic/pumipic.cc#L155) in the order defined in apf::tet_tri_verts. 
5. If all in (3) are positive, divide them by total volume to get barycentric coordinates. Get the last one from the rest of 3. 
6. Store the element ID, and barycentric coordinates from (5) as weights for use in 'mesh to particle' field interpolation. [code here](https://github.com/kumargp/GITRm/blob/dev/pumipic/pumipic.cc#L19)

7. Use the above element ID for updating the particle handle.

**For Triangle mesh, the pre-calculated co-factors are used to speed up. For Tetrahedron it is useful to search for any such ways**.

***

**Input**
* B Field
* Geometry (3D), and sheath geometry. This, [used in GITR,](https://github.com/SCOREC/GITRm/wiki/GITR-Geometry-Structure) may be pre-processed for a grid. (Need to understand the hash values).
* Background Plasma Profiles: Temperature, Density, FlowVelocity, #ions, #electrons. [Ref: GITR](https://github.com/SCOREC/GITRm/wiki/GITR-Fields-(profile)-structure)
* Background species: Z, amu, nSpecies
* E Field (not used in GITR). (In 3D, distance to surface is not useful, as per [Tim's slide](https://github.com/SCOREC/GITRm/blob/master/dist_surface.png))
*  \# GITR uses: [connection Length](http://fusionwiki.ciemat.es/wiki/Connection_length) (example, used 50 meter; higher toward [core](http://cdn.iopscience.com/images/0741-3335/59/2/025018/Full/ppcfaa5396f2_lr.jpg)): positions, nTraceSteps, radial step. (Need to understand more to decide).

**Output**
* Surface model: Energies, angles, gross Deposition, gross Erosion (of surface), Sputtering Yield, surface Numbers, Particles Crossing.
* Particle tracks: position, velocity (x, y, z; vx, vy, vz); charge, weight; hitWall, weight, histories 
* Spectroscopy: store energy in gridX bins, gridZ bins


**Mesh**

Generate 3D graded mesh, and refine it towards the wall. Is it possible to do it based on input field gradient ?.
Need to understand particle motion in order to partition the mesh. It seems to be more of axial except at divertor (which leads the outgoing particles to a 'target' surface), where radial direction is picked up.

**Fields**

Interpolate fields to align with the mesh. Store 3D fields on the mesh, if the scales (resolution) are same. 2D fields can be kept separate to reduce storage.

**Particle Initialization**

Need to understand the purpose of [particles initialized in GITR](https://github.com/SCOREC/GITRm/wiki/GITR-Particle-Initialization) as a grid. If this is needed, then a pre-calculation will be needed. May start with uniform sampling, which may be changed later if needed.

**Particle Move Algorithm** (to use GITR [Boris Move](https://github.com/ORNL-Fusion/GITR/blob/master/include/boris.h#L735) )

**Background Grid**

If the particle is moved more than a few elements in one step, adjacency search cannot be used alone. 3D rectangular background grid of suitable resolution may be used. The containing elements handles need to be stored in the corresponding grid by preprocessing. Signed distance to surface (in, on, out) can be stored in the grid to help searching. An example in 2D is [here](https://github.com/SCOREC/GITRm/blob/master/signed_distance.png) extracted from [here](https://www.sciencedirect.com/science/article/pii/S1738573317303145?via%3Dihub). If 3D fields are used, distance to surface is not useful for calculating E(above).


**Boundary Crossing** (ref: GITR [geometry check](https://github.com/ORNL-Fusion/GITR/blob/master/include/geometryCheck.h#L57) )

Combined with the above background grid approach, a 3D adjacency search may be used to support the search on the boundary.

***
***
### Structure of GITRm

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

Future Questions to Tim

Many questions are overlapping.

Are imputrities initialized uniformly along the boundary (on or close to wall) of plasma ?.

Do the impurities  move randomly toward (1) the core plasma radially inwards, (2) parallel to magnetic field, as well as (3) walls ?. Is there any preferred direction at any stage of particles ?.

How far the particles move in a single push, on the average (and maximum)?.

Do the ionized particles move towards wall in any prefered way ?. Is flux surface important ?.

Are different species treated in different time steps ?.

Do we need to track the electrons (produced by neutrals upon ionization) ?.

***