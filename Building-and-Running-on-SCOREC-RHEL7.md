See https://github.com/SCOREC/particle_structures/wiki/Building-and-Running-on-SCOREC-RHEL7 for building the PUMIPic dependencies.

The following instructions apply to the SCOREC RedHat 7 systems with NVIDIA Pascal GPUs (`blockade` and `pachisi`).

Setup the environment

```
module load gcc mpich cmake
export kk=/path/to/kokkos/install
export oh=/path/to/omega_h/install
export ps=/path/to/particle_structures/install
cuda=/usr/local/cuda-10.1
export PATH=$cuda/bin:$PATH
export LD_LIBRARY_PATH=$cuda/lib64:$LD_LIBRARY_PATH
export CMAKE_PREFIX_PATH=${kk}/lib/CMake/Kokkos/:$oh:$ps:$CMAKE_PREFIX_PATH
export MPICH_CXX=/path/to/kokkos/bin/nvcc_wrapper
```

Clone the repo, run cmake, then build.

```
git clone git@github.com:SCOREC/pumi-pic.git
cd pumi-pic
git submodule init 
git submodule update # download test data
cd -
mkdir build-pumipic-cuda-rhel7
cd !$
cmake ../pumi-pic/ -DCMAKE_CXX_COMPILER=mpicxx -DIS_TESTING=ON -DTEST_DATA_DIR=../pumi-pic/pumipic-data
make install -j8
ctest  # all tests should pass
```