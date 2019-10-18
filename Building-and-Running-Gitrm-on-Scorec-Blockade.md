### create new branch (one time)
```
git clone <pumi-pic>
cd pumi-pic
git checkout push
git checkout -b gitrm_collision
git checkout gitrm_collision
# create new/copy files, edit, compile, run 
git add .
git commit -m "Added Collision Routine"
git push origin gitrm_collision
```

## Gitrm Building and Running on blockade
```
git clone <pumi-pic>
cd pumi-pic
git checkout <branch>
cd ../
mkdir build-dir
```

 Make environoment and config scripts and put  in pwd
```
source ../pumi-pic/envBlockadeCuda.sh
cd build-dir
../pumi-pic/doConfig.sh ../pumi-pic </path/to/particle_structures/cuda_install/dir>
make -j 8
```

 Keep run.sh in ../ 
```
../run.sh <#ptcls> <#time-steps>  &> log-gitrm
```

----------------
 envBlockadeCuda.sh
``` 
module purge
module load gcc
module load mpich
module load cmake
kk=/lore/cwsmith/develop/build-kokkos-blockade-cuda/install
omega_h=/lore/cwsmith/develop/build-omegah-blockade-cuda/install
export CMAKE_PREFIX_PATH=$kk:$omega_h:$CMAKE_PREFIX_PATH
export MPICH_CXX=/lore/cwsmith/develop/kokkos/bin/nvcc_wrapper
cuda=/usr/local/cuda-10.1
export PATH=$cuda/bin:$PATH
export LD_LIBRARY_PATH=$cuda/lib64:$LD_LIBRARY_PATH
```
-----------------

 run.sh .  Compare the run.sh with neutralTracking.cpp usage.

```
#!/bin/bash

./test/neutralTracking --kokkos-threads=1  \
  ../pisces_curvref.osh ../particleSourceHighFlux_pisces  $1 $2 $3 $4
```
 
 
 

