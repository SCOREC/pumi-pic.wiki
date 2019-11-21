## GITR References

The fusion GITR web site : https://github.com/ORNL-Fusion/GITR

### 2017 

[Impurity Migration Simulation of PISCES-A He Exposed Tungsten With GITR - Tim Younkin APS-DPP 2017, Milwaukee, Wisconsin.](https://collab.cels.anl.gov/display/PSIscidac2/Publications+and+Presentations?preview=/40571592/40573866/APSDPP2017_Younkin0.pdf)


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

### How GITR works

#### Geometry check
* Access particle pointer, and calculate 
    dpath = sqrt((x-xprev)*(x-xprev) + (y-yprev)*(y-yprev) + (z-zprev)*(z-zprev));
* ..



InputConfiguration files: [File1](https://github.com/ORNL-Fusion/GITR/blob/master/examples/operatorTests/singleParticleMotion/gyroMotion/input/gitrInput.cfg), [File2](https://github.com/ORNL-Fusion/GITR/blob/master/examples/hackathonBenchmark/gitrInput.cfg)

[Geometry configuration](https://github.com/ORNL-Fusion/GITR/blob/master/examples/hackathonBenchmark/gitrGeometry.cfg)

**Particle Initialization**

Tracer particles initialized to each point in a grid of connection length intervals. The connection length values are pre-computed and used in the core calculation.

**Pre-computing Connection Length**

In order to trace the field lines (and the length along them), this algorithm launches two particles from each grid point. One going along the field in the positive direction, one going along the field in the negative direction. This allows us to sum the two paths in order to get the total Bfield connection length. The variable noIntersection nodes is an array which stores information (0 or 1) that says if the tracer particle launched from a particular node or grid point has intersected a **surface**. This field line trace iteration for particles is a pre-computation of magnetic connection length that will be used in the core calculation. It does make use of the particles and Boundary classes and is therefore very similar to the impurity particle tracking calculation.

**Particle Move (Boris Move) [here](https://github.com/ORNL-Fusion/GITR/blob/master/include/boris.h#L735)**

* This is done by the integration of the Lorentz equation of motion (ODE), part of impurity transport equation. (Impurity particles follow helical path).

**Boundary Crossing [here](https://github.com/ORNL-Fusion/GITR/blob/master/include/geometryCheck.h#L57)**

For either a 2D or 3D geometry the last particle step is examined to see if a boundary was crossed. If a boundary is crossed, the position of intersection is calculated. If a boundary is not crossed, the position is then updated.

Boundary_init uses the background plasma profiles and B-field to generate some values that can later be utilized to move particles. For example if a particle is near a boundary, it can use the debyLength to approximate a local E field force. Surfaces is a structure that should be update during the main loop. It is a new idea/implementation that is not complete. These objects should be responsible for storing data on the flux to specified surfaces.

**Presheath Efield**

This can be either an input profile, or an analytic calculation. 3D representation of the background
fields on a uniform grid while resolving the short spatial scales near the wall would preclude single node simulation (> 100 GB). An analytic form used for the sheath based on **distance-to-surface**.

**Impurity source**
Sputtering model (F-TRIDYN) for energy and angle of impurity particles.

***

## GITR Working


* Magnetic field (br, bt, bz) is stored in a grid. see [here](https://github.com/SCOREC/uGITR/wiki/GITR-BField-structure)


* Geometry array  of ['boundaries'](https://github.com/ORNL-Fusion/GITR/blob/master/include/Boundary.h#L26) is created and geometry [data](https://github.com/SCOREC/uGITR/wiki/GITR-Geometry-Structure) is [imported](https://github.com/ORNL-Fusion/GITR/blob/master/src/utils.cpp#L438) to the [array](https://github.com/ORNL-Fusion/GITR/blob/master/src/gitr.cpp#L281). The 'surfaces' are counted, if it is marked so in the input file.

Boundary members are pre-set 
<pre>
    #if USE3DTETGEOM > 0
      const int nBoundaryMembers = 38;
    #else
      const int nBoundaryMembers = 36;
</pre>


* Surfaces [array](https://github.com/ORNL-Fusion/GITR/blob/master/src/gitr.cpp#L373) is created using the number of surfaces counted above and info from configuration file:
  
<pre>
surfaces = 
{
    useMaterialSurfaces=1;
    flux = 
    {
        nE=200;
        E0 = 0.0;
        E = 1000.0;
        nA = 30;
        A0 = 0.0;
        A = 90.0;
    }
}
</pre>

<pre>
* Geometry hash [as given [here](https://github.com/SCOREC/uGITR/wiki/GITR-Geometry-Structure) information from the configuration file is used to create the hash [arrays](https://github.com/ORNL-Fusion/GITR/blob/master/src/gitr.cpp#L406)
    sim::Array<int> nR_closeGeom(nHashes,0);
    sim::Array<int> nY_closeGeom(nHashes,0);
    sim::Array<int> nZ_closeGeom(nHashes,0);
    sim::Array<int> nHashPoints(nHashes,0);
    sim::Array<int> n_closeGeomElements(nHashes,0);

Get these values from file for each (1 or 2) of the hashes in the array. 
Example(nR = 600; nZ = 900; n = 10;)

</pre>

***

## GPU use in GITR

The following is a typical use of GPU in current GITR. The function called, geometry_check is coded just as a normal C++ without any major change in structure specifically for data parallel use. The atomic operation is used for thread safety. The main difference is the way it is called using thrust. There was a brief discussion on the GITR call. They are trying to use kokkos in Xolotl, but it seems it is not as easy as using thrust.

geometry_check geometry_check0(particleArray, ....);

```C++
//Time step loop
for(tt; tt< nTimesteps; tt++)
{
    thrust::for_each(thrust::device, particleBegin+pStartIndx[world_rank],      
    particleBegin+pStartIndx[world_rank]+nActiveParticlesOnRank[world_rank], geometry_check0);

…
}

class geometry_check
{
// constructor, sets some variables

__device__  
void operator()(std::size_t indx) const 
{ 
	//normal coding, except using atomicAdd if CUDA available.

	if(hit==0.0)
   	{
   		Copy variables from passed pointer to local variables etc.
        		Calculate SQRT, etc.
        		if(periodic)
        		{
             		       Calculate atan2f, SQRT, angle etc. 
             		        if(angle < boundary_angle)
            			{
                 			Calculate x, v etc using sin, cos..
          			}
         			else ...
       		        }//if

       		for( ) //hashes
       		{
			if() select the hash
                }
        }
    	if(surface)
   	{
              	if()
              	{
			#if USE_CUDA > 0
                  		atomicAdd(&surfaces->energy[ind], particlesPointer->weight[indx]);
				atomicAdd(...);
			#else ...
		}
	}
}
}; //class
```
***
## Pisces Test case  Geometry


```
C1 = (0,0,-0.05)
D1 = .152
H1 = 0.6

C2=C1=(0,0,-0.05)
D2 = 0.0975
H2 = 0.05 (so that the W surface is at z=0)

C3 = (0.0446,0,0)
D3 = 0.01
H3 = .14275
```
14 segments:
Edges of cylinder/divisions in z coordinates for insulating piece and 13 beads (15 values including top and bottom )    
z=0, 0.01275, 0.02275, 0.03275, 0.04275, 0.05275, 0.06275, 0.07275, 0.08275, 0.09275, 0.10275, 0.11275, 0.12275, 0.13275, 0.14275  

***

## Force evaluation
In DCS, GITR doesn't compile with this option.
If it is not done, does it affect simulation ? Is it only for debugging and plotting ?

Sets properties of first nR_force x nZ_force particles here https://github.com/ORNL-Fusion/GITR/blob/master/src/gitr.cpp#L3453. Ion temperature is set as E field by this https://github.com/ORNL-Fusion/GITR/blob/master/include/Particles.h#L97. So, particle velocities of these first few (many) particles are 
changed before initializing Boris move, and all physics. At the end of force evaluation and initialization of physics functions, particle properties are reset to be that from file.