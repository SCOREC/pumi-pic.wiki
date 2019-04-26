### Current
* Dist2Bdry pre-processing tested by visualizing in paraview, for selected elements.
* Testing conversion to CSR started.

### Issues
* Sub-Function call from LAMBDA causes the passed arguments to be const. How to have common functions for data update ?

* Omega_h parallel_reduce not working ! Used kokkos for now

### Next
* Test calculating dist2bdry for particles

### TODO
* Write test routine for dist to bdry. Using breadth first search  ?
* pisces mesh elem id 9 is exposed, but not as per side_is_exposed.
   Check if the mesh created matches with the mesh data
