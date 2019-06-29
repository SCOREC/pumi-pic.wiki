XGC, and XGCm, operate on a 2d triangular mesh. Particles are tracked throughout a swept 3D representation of this domain using cylindrical coordinates.  Mesh field values are tracked on poloidal planes that have a constant angle between planes.  For example, if there are eight planes then each plane is 45 degrees apart in theta.

The key operations in an XGC 'push' are
- particle displacement - compute the new position of a given particle
- particle-to-mesh - transform particle information to fields on the mesh
- mesh-to-particle - transform mesh field information to particles

In XGCm the parent element (a triangle) for a given particle is determined based on the r,z (in-plane) coordinates of a particle (as computed by the particle displacement step).  We refer to this as the 'virtual' parent element, `V`.  To perform the subsequent particle-to-mesh operation XGC must project the particle to the -1 (behind) and +1 (ahead) poloidal planes based on the value of the third particle coordinate in the toroidal direction, theta.  We refer to these as the 'real' `R^-1` and `R^+1` elements. The assumption here is that a particle never exactly exists on a poloidal plane and must be projected to the nearest planes to its left and right (or  behind and ahead of it). An adjacency search is used to locate `R^-1` and `R^+1` from `V`.

In PUMIPic the following sequence of operations will be used to support the 'push' cycle:

- get_particle_displacement(V_i-1)
- store_virtual_position(V_i) // in particle structure with particle
- R_i+1,-1 <- project_particle(V_i+1,-1)
- adjacency_search(V_i+1,R_i+1)