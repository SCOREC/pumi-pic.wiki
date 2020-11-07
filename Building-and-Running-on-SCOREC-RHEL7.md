The following instructions apply to the SCOREC RedHat 7 systems with NVIDIA Turing GPUs.  Specific instructions are given for cards with the Turing (e.g., in the `blockade` system), Pascal (e.g., `pachisi`) and Maxwell architectures.

## Setup the environment
```
export root=$PWD # This is the directory containing the kokkos and omega_h repos as subdirs
module load gcc mpich cmake
function getname() {
  name=$1
  buildSuffix=blockade-cuda
  echo "build-${name}-${buildSuffix}"
}
export engpar=$root/`getname engpar`/install # This is where engpar will be (or is) installed
export kk=$root/`getname kokkos`/install   # This is where kokkos will be (or is) installed
export oh=$root/`getname omegah`/install  # This is where omega_h will be (or is) installed
export pumipic=$root/`getname pumipic`/install # This is where PumiPIC will be (or is) installed
module load cuda/10.1
export LD_LIBRARY_PATH=$cuda/lib64:$LD_LIBRARY_PATH
export CMAKE_PREFIX_PATH=$engpar:$kk:$oh:$CMAKE_PREFIX_PATH
export MPICH_CXX=$root/kokkos/bin/nvcc_wrapper
```

## Kokkos
Build Kokkos with the serial and CUDA backends with debugging (bounds checking) and profiling (integration with kokkos-tools) enabled.

Clone the repo, run cmake, then build and install.

```
cd $root
git clone git@github.com:kokkos/kokkos.git
cd kokkos
git checkout 2.9.00
cd -
mkdir -p $kk
cd $_/..
cmake ../kokkos -DCMAKE_CXX_COMPILER=$root/kokkos/bin/nvcc_wrapper \
-DCMAKE_CXX_FLAGS= -DKOKKOS_ARCH=Turing75 \
-DKOKKOS_ENABLE_SERIAL=ON -DKOKKOS_ENABLE_OPENMP=off -DKOKKOS_ENABLE_CUDA=on \
-DKOKKOS_ENABLE_CUDA_LAMBDA=on -DKOKKOS_ENABLE_DEBUG=on \
-DKOKKOS_ENABLE_PROFILING=on -DCMAKE_INSTALL_PREFIX=$kk
make install -j8
```

### Note:
For desktop with other types of GPU, the `cmake` flag, `-DKOKKOS_ARCH=Turing75`, could be changed to accommodate the specific GPU architecture.
* Check the GPU type, using `nvidia-smi` command; the output contains the GPU type. 
* Find the corresponding GPU architecture according to this [nvidia web page](https://developer.nvidia.com/cuda-gpus#compute), or the article [`Matching SM architectures (CUDA arch and CUDA gencode) for various NVIDIA cards`](https://arnon.dk/matching-sm-architectures-arch-and-gencode-for-various-nvidia-cards/).
* Refer to kokkos [CMakelist.txt](https://github.com/kokkos/kokkos/blob/2983b80d9aeafabb81f2c8c1c5a49b40cc0856cb/Makefile.kokkos#L6-L13) file, to set the corresponding `cmake` flag. For example, GTX970 has a Maxwell architecture with compute capability `5.2`, the cmake flag is set as `-DKOKKOS_ARCH=Maxwell52`. Likewise, Quadro P4000 and the GTX1080ti (Pascal) should be set to `Pascal61`.

## EnGPar

```
cd $root
git clone git@github.com:SCOREC/EnGPar.git
cd EnGPar
cd -
mkdir -p $engpar
cd $_/..
bk=$MPICH_CXX
export MPICH_CXX=g++
cmake ../EnGPar -DCMAKE_INSTALL_PREFIX=$engpar -DCMAKE_C_COMPILER="mpicc" -DCMAKE_CXX_COMPILER="mpicxx" -DCMAKE_CXX_FLAGS="-std=c++11" -DENABLE_PARMETIS=OFF -DENABLE_PUMI=OFF -DIS_TESTING=OFF
export MPICH_CXX=$bk
make install -j8
```
Note: Loading the `pumi` module in step one provides all of the dependencies of EnGPar

## Omega_h

Setup the environment - the following assumes that the kokkos build environment was setup

Clone the repo, run cmake, then build and install.

```
cd $root
git clone git@github.com:SNLComputation/omega_h.git
cd omega_h
git checkout v9.29.2
cd -
mkdir -p $oh
cd $_/..
cmake ../omega_h/ -DCMAKE_INSTALL_PREFIX=$oh -DBUILD_SHARED_LIBS=OFF -DOmega_h_USE_CUDA=on -DOmega_h_CUDA_ARCH=sm_75 -DOmega_h_USE_MPI=on -DCMAKE_CXX_COMPILER=`which mpicxx` -DOmega_h_USE_Kokkos=ON -DKokkos_PREFIX=$kk/lib/CMake/
make install -j8 # this takes a few minutes
```

### Note:
As explained in `Kokkos` build section, change the `SM` cmake flag, `-DOmega_h_CUDA_ARCH=sm_75`, according to the GPU type if different from above build instruction. You should be able to find the `sm` flag for the specific GPU in this [nvidia web page](https://developer.nvidia.com/cuda-gpus#compute) , where the `sm` number is the same as `compute capability`. For example, GTX970 (Maxwell) has a `compute capability` of `5.2`, hence the cmake flag should be set as `-DOmega_h_CUDA_ARCH=sm_52`.  Likewise, Quadro P4000 and the GTX1080ti (Pascal) should be set to `sm_61`.

## PUMIPic
Clone the repo, run cmake, then build.

```
cd $root
git clone git@github.com:SCOREC/pumi-pic.git
cd pumi-pic
git submodule init 
git submodule update # download test data
cd -
mkdir -p $pumipic
cd $_/..
cmake ../pumi-pic/ -DCMAKE_CXX_COMPILER=mpicxx -DIS_TESTING=ON -DPS_IS_TESTING=ON \
-DTEST_DATA_DIR=../pumi-pic/pumipic-data -DCMAKE_CXX_FLAGS="-arch=sm_75" \
-DOmega_h_PREFIX=$oh -DEnGPar_PREFIX=$engpar -DCMAKE_INSTALL_PREFIX=$PWD/install
make install -j8
ctest  # all tests should pass
```

### Note:
After initial testing shows that all tests pass, switching PS_IS_TESTING to OFF is suggested if developing for pumipic, but not for particle structures as this will greatly decrease build and test times.


## Building Omega_h in serial for debugging


```
git clone git@github.com:SNLComputation/omega_h.git
cd omega_h
git checkout v9.29.2
cd -
mkdir build-omegah-serial-rhel7
cd $_/..
cmake ../omega_h/ -DCMAKE_INSTALL_PREFIX=$oh -DBUILD_SHARED_LIBS=OFF -DOmega_h_USE_CUDA=OFF -DCMAKE_CXX_COMPILER=g++ -DOmega_h_USE_Kokkos=OFF -DOmega_h_CXX_OPTIMIZE=OFF
make install -j8 # this takes a few minutes
```