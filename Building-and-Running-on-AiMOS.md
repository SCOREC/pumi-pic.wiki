The following instructions apply to the CCI AiMOS system with NVIDIA V100 GPUs.

## Setup the environment

For simplicity, the instructions assume that the repos and build directories
are in your `~/barn` directory.  Change the setting of `root` below if you prefer to
use a different directory.

```
export root=~/barn
module load gcc/7.4.0/1 spectrum-mpi/10.3 cmake
build=build-dcs-gcc74
export kk=$root/${build}-kokkos/install
export engpar=$root/${build}-engpar/install
export oh=$root/${build}-omegah/install
export pp=$root/${build}-pumipic/install
export cab=$root/${build}-cabana/install
cuda=/usr/local/cuda-10.1
export PATH=$cuda/bin:$PATH
export LD_LIBRARY_PATH=$cuda/lib64:$LD_LIBRARY_PATH
export CMAKE_PREFIX_PATH=$kk:$oh:$engpar:$pp:$cab:$CMAKE_PREFIX_PATH
export OMPI_CXX=$root/kokkos/bin/nvcc_wrapper
export OMPI_CC=gcc
```

## Kokkos
Build Kokkos with the serial and CUDA backends with debugging (bounds checking) and profiling (integration with kokkos-tools) enabled.

Clone the repo, run cmake, then build and install.

```
cd $root
git clone https://github.com/kokkos/kokkos.git
cd kokkos
git checkout 2.9.00
cd -
mkdir -p $kk
cd !$/..
cmake3 ../kokkos -DCMAKE_CXX_COMPILER=$root/kokkos/bin/nvcc_wrapper \
-DKOKKOS_ARCH=Volta70 -DKOKKOS_ENABLE_SERIAL=ON \
-DKOKKOS_ENABLE_OPENMP=off -DKOKKOS_ENABLE_CUDA=on \
-DKOKKOS_ENABLE_CUDA_LAMBDA=on -DKOKKOS_ENABLE_DEBUG=on \
-DKOKKOS_ENABLE_PROFILING=on -DCMAKE_INSTALL_PREFIX=$kk
make install -j8
```

## EnGPar

```
cd $root
git clone https://github.com/SCOREC/EnGPar.git
mkdir -p $engpar
cd !$/..
cmake3 ../EnGPar -DCMAKE_INSTALL_PREFIX=$engpar -DCMAKE_C_COMPILER="mpicc" -DCMAKE_CXX_COMPILER="mpicxx" -DCMAKE_CXX_FLAGS="-std=c++11" -DENABLE_PARMETIS=OFF -DENABLE_PUMI=OFF -DIS_TESTING=OFF
make install -j8
```

## Omega_h

Clone the repo, run cmake, then build and install.

```
cd $root
git clone https://github.com/SNLComputation/omega_h.git
cd omega_h
git checkout v9.29.2
cd -
mkdir -p $oh
cd !$/..
cmake3 ../omega_h -DCMAKE_INSTALL_PREFIX=$oh -DBUILD_SHARED_LIBS=OFF \
-DOmega_h_USE_CUDA=on -DOmega_h_CUDA_ARCH=sm_70 -DOmega_h_USE_MPI=on \
-DCMAKE_CXX_COMPILER=`which mpicxx` -DOmega_h_USE_Kokkos=ON \
-DKokkos_PREFIX=$kk/lib/CMake/
make install -j8 # this takes a few minutes
```

## PUMIPic Without Cabana

Clone the repo, run cmake, then build.

```
cd $root
git clone https://github.com/SCOREC/pumi-pic.git
cd pumi-pic
git clone https://github.com/SCOREC/pumipic-data.git
cd -
mkdir -p $pp
cd !$/..
cmake3 ../pumi-pic -DCMAKE_CXX_COMPILER=mpicxx -DIS_TESTING=ON \
-DPS_IS_TESTING=ON -DTEST_DATA_DIR=../pumi-pic/pumipic-data -DCMAKE_CXX_FLAGS="-arch=sm_70" \
-DOmega_h_PREFIX=$oh -DEnGPar_PREFIX=$engpar -DCMAKE_INSTALL_PREFIX=$pp
make install -j8
# test the install
ctest3 # all tests should pass
```


## PUMIPic With Cabana

### Cabana

```
cd $root
git clone https://github.com/ECP-copa/Cabana.git cabana
cd cabana
git checkout 4d1ed88
#this version builds with kokkos 2.9.00 and removes the implementation
# of cabana::isInitialized and cabana::finalize from Cabana_Core.hpp
mkdir -p $cab
cd $_/..
cmake3 ../cabana \
  -DCMAKE_BUILD_TYPE="Release" \
  -DCMAKE_CXX_COMPILER=$root/kokkos/bin/nvcc_wrapper \
  -DCabana_ENABLE_TESTING=ON \
  -DCabana_ENABLE_EXAMPLES=ON \
  -DCabana_ENABLE_Cuda=ON \
  -DCMAKE_INSTALL_PREFIX=$cab
make -j 24 install
ctest
```


### PUMIPic

```
cd $root
git clone https://github.com/SCOREC/pumi-pic.git
cd pumi-pic
git checkout cabmBuild
git clone https://github.com/SCOREC/pumipic-data.git
cd -
mkdir -p $pp
cd !$/..
cmake3 ../pumi-pic \
-DCMAKE_CXX_COMPILER=mpicxx \
-DIS_TESTING=ON \
-DPS_IS_TESTING=ON \
-DTEST_DATA_DIR=../pumi-pic/pumipic-data \
-DKokkos_PREFIX=$kk \
-DOmega_h_PREFIX=$oh \
-DEnGPar_PREFIX=$engpar \
-DCabana_INSTALL_DIR=$cab  \
-DENABLE_CABANA=on \
-DCMAKE_INSTALL_PREFIX=$pp
make install -j8
```