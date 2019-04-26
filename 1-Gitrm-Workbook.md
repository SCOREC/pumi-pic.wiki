### Current
* Dist2Bdry pre-processing tested by visualizing in paraview, for selected elements.
* Testing conversion to CSR started.

### NOTE
* Commented out search_mesh and print functions and calls all over pumipic, due to error: multiple definition.


### Issues
* search_mesh and print functions in pumipic_adjacency.hpp cause error: multiple definition.

* Sub-Function call from LAMBDA causes the passed arguments to be const. How to have common functions for data update ?

* Omega_h parallel_reduce not working ! Used kokkos for now
The error is: Return type error . Return type of Lamdba function @
https://github.com/SNLComputation/omega_h/blob/9efc0edb1c1d8c54313880aa7c24956d10b95e8d/src/Omega_h_reduce.hpp#L26


### Next
* Test calculating dist2bdry for particles

### TODO
* Troubleshoot items in the above 'issues' and post 'issue' in github.
* Write test routine for dist to bdry. Using breadth first search  ?
* pisces mesh elem id 9 is exposed, but not as per side_is_exposed.
   Check if the mesh created matches with the mesh data
