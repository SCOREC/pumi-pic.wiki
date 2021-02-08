The instructions in the 'setup' section should be run once to get the stack of software built.  After that, the instructions in the 'develop' section should be followed to rebuild pumipic after making source code changes.

CUDA flags for the NVIDIA Turing GPUs are included below.  The scorec workstations `cranium` and `blockade` have Turing GPUs.

## setup

Create a directory to work from.  It will contain all source code and build directories.

```
mkdir pumipic_Cabm #this can be any name - just be consistent
cd pumipic_Cabm
```

Create an environment script `envRhel7_turing.sh` with the following contents:

```
export root=$PWD # This is the directory containing the kokkos and omega_h repos as subdirs
module load gcc mpich cmake
module load cuda/10.2
function getname() {
  name=$1
  machine=`hostname -s`
  buildSuffix=${machine}-cuda
  echo "build-${name}-${buildSuffix}"
}
export cab=$root/`getname cabana`/install # This is where cabana will be (or is) installed
export engpar=$root/`getname engpar`/install # This is where engpar will be (or is) installed
export kk=$root/`getname kokkos`/install   # This is where kokkos will be (or is) installed
export oh=$root/`getname omegah`/install  # This is where omega_h will be (or is) installed
export pumipic=$root/`getname pumipic`/install # This is where PumiPIC will be (or is) installed
export LD_LIBRARY_PATH=$CUDA_ROOT/lib64:$LD_LIBRARY_PATH
export CMAKE_PREFIX_PATH=$engpar:$kk:$oh:$cab:$CMAKE_PREFIX_PATH
export MPICH_CXX=$root/kokkos/bin/nvcc_wrapper

cm=`which cmake`
echo "cmake: $cm"
echo "kokkos install dir: $kk"
```


Create a file named `buildAll_turing.sh` with the following contents:

```
#!/bin/bash -e

cd $root
git clone git@github.com:kokkos/kokkos.git
cd kokkos
git checkout 2.9.00
cd -
mkdir -p $kk
cd $_/..
cmake ../kokkos -DCMAKE_CXX_COMPILER=$root/kokkos/bin/nvcc_wrapper \
  -DKOKKOS_ARCH=Turing75 \
  -DKOKKOS_ENABLE_SERIAL=ON -DKOKKOS_ENABLE_OPENMP=off -DKOKKOS_ENABLE_CUDA=on \
  -DKOKKOS_ENABLE_CUDA_LAMBDA=on -DKOKKOS_ENABLE_DEBUG=on \
  -DKOKKOS_ENABLE_PROFILING=on -DCMAKE_INSTALL_PREFIX=$kk
make install -j8

cd $root
git clone git@github.com:ECP-copa/Cabana.git cabana
cd cabana
git checkout 4d1ed88
#this version builds with kokkos 2.9.00 and removes the implementation
# of cabana::isInitialized and cabana::finalize from Cabana_Core.hpp
mkdir -p $cab
cd $_/..
cmake ../cabana \
  -DCMAKE_BUILD_TYPE="Debug" \
  -DCMAKE_CXX_COMPILER=$root/kokkos/bin/nvcc_wrapper \
  -DCabana_ENABLE_TESTING=ON \
  -DCabana_ENABLE_EXAMPLES=ON \
  -DCabana_ENABLE_Cuda=ON \
  -DCMAKE_INSTALL_PREFIX=$cab
make -j 24 install
ctest

cd $root
git clone git@github.com:SCOREC/EnGPar.git
cd EnGPar
cd -
mkdir -p $engpar
cd $_/..
cmake ../EnGPar \
  -DCMAKE_INSTALL_PREFIX=$engpar \
  -DCMAKE_C_COMPILER="mpicc" \
  -DCMAKE_CXX_COMPILER="mpicxx" \
  -DCMAKE_CXX_FLAGS="-std=c++11" \
  -DENABLE_PARMETIS=OFF \
  -DENABLE_PUMI=OFF \
  -DIS_TESTING=OFF
make install -j8

cd $root
git clone git@github.com:SNLComputation/omega_h.git
cd omega_h
git checkout v9.29.2
cd -
mkdir -p $oh
cd $_/..
cmake ../omega_h/ -DCMAKE_INSTALL_PREFIX=$oh -DBUILD_SHARED_LIBS=OFF \
-DOmega_h_USE_CUDA=on -DOmega_h_CUDA_ARCH=sm_75 -DOmega_h_USE_MPI=on \
-DCMAKE_CXX_COMPILER=`which mpicxx` -DOmega_h_USE_Kokkos=ON \
-DKokkos_PREFIX=$kk/lib/CMake/
make install -j8 # this takes a few minutes

cd $root
git clone git@github.com:SCOREC/pumi-pic.git
cd pumi-pic
git checkout cabmBuild
git submodule init 
git submodule update # download test data
cd -
mkdir -p $pumipic
cd $_/..
echo $CMAKE_PREFIX_PATH
cmake ../pumi-pic/  \
  -DCMAKE_CXX_COMPILER=mpicxx  \
  -DIS_TESTING=ON  \
  -DPS_IS_TESTING=ON  \
  -DTEST_DATA_DIR=../pumi-pic/pumipic-data  \
  -DOmega_h_PREFIX=$oh  \
  -DKokkos_PREFIX=$kk  \
  -DEnGPar_PREFIX=$engpar  \
  -DCabana_INSTALL_DIR=$cab  \
  -DENABLE_CABANA=on \
  -DCMAKE_INSTALL_PREFIX=$PWD/install
make -j8 install
ctest  # all tests should pass
```

Make the script executable:

```
chmod +x buildAll_turing.sh
```


Source the environment script from this work directory:

```
source envRhel7_turing.sh
```

Run the build script:

```
./buildAll_turing.sh
```


## develop

To resume work on pumipic run the following commands to setup your environment:

```
cd pumipic_Cabm
source envRhel7_turing.sh
```

Note, `envRhel7_turing.sh` **MUST** be sourced from the top-level work directory (`pumipic_Cabm`).

Always do this before either of the following steps.

### C++ source changes only

Assuming changes existing pumipic C++ source/header files were made you can just run make as follows:

```
cd build-pumipic-*/ #the machine name will be in the directory name
make
```

### CMake changes

If CMake files were changed (i.e., to add new C++ source files) then you should delete the contents of the build directory (`rm -rf build-pumipic-*`), then rerun `cmake`, and `make`:

```
mkdir $pumipic
cd $pumipic/..
cmake ../pumi-pic/  \
  -DCMAKE_CXX_COMPILER=mpicxx  \
  -DIS_TESTING=ON  \
  -DPS_IS_TESTING=ON  \
  -DTEST_DATA_DIR=../pumi-pic/pumipic-data  \
  -DOmega_h_PREFIX=$oh  \
  -DKokkos_PREFIX=$kk  \
  -DEnGPar_PREFIX=$engpar  \
  -DCabana_INSTALL_DIR=$cab  \
  -DENABLE_CABANA=on \
  -DCMAKE_INSTALL_PREFIX=$PWD/install
make install -j8
```

