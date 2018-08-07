#### [Particle Data Structure](https://github.com/ORNL-Fusion/GITR/blob/master/include/Particles.h)
<pre>
Arrays of: index, Position, previous position, velocity, Z, amu, charge, newVelocity, hitWall, wallHit, 
           transitTime, distTraveled, wallIndex, perpDistanceToSurface, weight, PionizationPrevious, 
           PrecombinationPrevious, firstIonizationZ, firstIonizationT
</pre>

#### [Boundary Data Structure](https://github.com/ORNL-Fusion/GITR/blob/master/include/Boundary.h)
    periodic,pointLine,surfaceNumber,surface,xyz's,a,b,c,d,plane_norm,area,slope_dzdx,
    intercept_z,Z,amu, potential,ChildLangmuirDist,hitWall,length,distanceToParticle,
     angle,fd,density, ti,ne,te, debyeLength, larmorRadius, flux,startingParticles,impacts,redeposit;

#### [Surfaces Data Structure](https://github.com/ORNL-Fusion/GITR/blob/master/include/Surfaces.h)
 <pre>
  nSurfaces,nE,nA,E0,E,A0,A,dE,dA;
  Arrays of :sumParticlesStrike,  gridE,gridA,sumWeightStrike,grossDeposition, 
             grossErosion,aveSputtYld, sputtYldCount, energyDistribution;
 </pre>

#### [Geometry](https://github.com/ORNL-Fusion/GITR/blob/master/include/hashGeom.h)
    nHashes, nLines, Boundary* boundary, x,y,z, n_closeGeomElements, closeGeom, nR, nY, nZ;

#### [Sheath Geometry](https://github.com/ORNL-Fusion/GITR/blob/master/include/hashGeomSheath.h) 
    nLines, Boundary* boundary, x,y,z, n_closeGeomElements, closeGeom, nR, nY, nZ;

#### [geometry_check](https://github.com/ORNL-Fusion/GITR/blob/master/include/geometryCheck.h#L22)
    Particles *particlesPointer;
    Boundary  *boundaryVector;
    Surfaces *surfaces;
    nLines, dt, nHashes, n[R,Y,Z]_closeGeom, n_closeGeomElements,closeGeomGrid[r,y,z],closeGeom;
    nEdist, E0dist, Edist,nAdist, A0dist, Adist;