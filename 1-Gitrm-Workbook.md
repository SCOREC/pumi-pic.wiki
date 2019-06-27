### Questions:
* 3D and 2D LcS files of sizes: 39 MB and 7 MB. IS 3D created from 2D ? How ?

### TODO
* Pisces mesh and fields
* Particle source has different type of files: 3D and 2D with cyl_symm
* LCs input file
* Surface model input files, 

        ftridyn.nc
       /pisces/piscesLowFlux/updated/input/cumulativeEA.txt

* pisces mesh elem id 9 is exposed, but not as per side_is_exposed.
   Check if the mesh created matches with the mesh data

### Issues

Kokkos::atomic_exchange is used, since I couldn't find omega_h equivalent.
This will be a problem if CUDA is used without Kokkos.

Using trilinos/develop-debug-openmp-me4zjkw with omega-h/9.27.0-mpi-trilinosDebug-cqcs3zy
//parallel_Reduce in omega_h is not working:
// GitrmMEsh.cpp line:396
    total = o::parallel_reduce(nel, OMEGA_H_LAMBDA(
     const int& i, o::LO& update){
        update += bdryFlags[i];  //()
   }, "BdryFillCheck");

no matching function for call to ‘parallel_reduce'. 
Actual error is: **error: no type named ‘value_type’**.
This seems to be the problem in getting return type of the lambda function from T, which is auto.


Omega_h parallel_reduce error with **previous build** of omega_h:
The error is: Return type error . Return type of Lamdba function @
https://github.com/SNLComputation/omega_h/blob/9efc0edb1c1d8c54313880aa7c24956d10b95e8d/src/Omega_h_reduce.hpp#L26

* https://github.com/SCOREC/pumi-pic/issues/22

* Sub-Function call from LAMBDA causes the passed arguments to be const. How to have common functions for data update ?



