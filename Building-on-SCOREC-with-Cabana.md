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
export root=$PWD 
module use /opt/scorec/spack/dev/lmod/linux-rhel7-x86_64/Core
module unuse /opt/scorec/spack/lmod/linux-rhel7-x86_64/Core
module load gcc/7.4.0-c5aaloy cuda/10.2
module load mpich/3.3.1-bfezl2l
module load cmake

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
export CMAKE_PREFIX_PATH=$engpar:$kk:$kk/lib64/cmake:$oh:$cab:$CMAKE_PREFIX_PATH
export MPICH_CXX=$root/kokkos/bin/nvcc_wrapper

cm=`which cmake`
echo "cmake: $cm"
echo "kokkos install dir: $kk"
export NVCC_WRAPPER_SHOW_COMMANDS_BEING_RUN=1
```


Create a file named `buildAll_turing.sh` with the following contents:

```
cd $root
git clone git@github.com:kokkos/kokkos.git
cd kokkos
git checkout 3.1.00
cd -
mkdir -p $kk
cd $_/..
cmake ../kokkos \
  -DCMAKE_CXX_COMPILER=$root/kokkos/bin/nvcc_wrapper \
  -DKokkos_ARCH_TURING75=ON \
  -DKokkos_ENABLE_SERIAL=ON \
  -DKokkos_ENABLE_OPENMP=off \
  -DKokkos_ENABLE_CUDA=on \
  -DKokkos_ENABLE_CUDA_LAMBDA=on \
  -DKokkos_ENABLE_DEBUG=on \
  -DKokkos_ENABLE_PROFILING=on \
  -DCMAKE_INSTALL_PREFIX=$PWD/install
make -j 24 install

cd $root
git clone git@github.com:ECP-copa/Cabana.git cabana
cd cabana
git checkout 0.3.0
mkdir -p $cab
cd $_/..
cmake ../cabana \
  -DCMAKE_BUILD_TYPE="Debug" \
  -DCMAKE_CXX_COMPILER=nvcc_wrapper \
  -DCabana_ENABLE_TESTING=ON \
  -DCabana_ENABLE_EXAMPLES=ON \
  -DCabana_REQUIRE_CUDA=ON \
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

## omegah with kokkos - using old branch
cd $root
git clone git@github.com:SCOREC/omega_h.git
cd omega_h
git checkout cws/kokkos3
mkdir -p $oh
cd $_/..
cmake ~/develop/omegah \
  -DCMAKE_INSTALL_PREFIX=$oh \
  -DBUILD_SHARED_LIBS=OFF \
  -DOmega_h_USE_Kokkos=ON \
  -DOmega_h_USE_CUDA=on \
  -DOmega_h_USE_MPI=on  \
  -DCMAKE_CXX_COMPILER=`which mpicxx` \
  -DKokkos_PREFIX=$kk/lib64/cmake
make VERBOSE=1 -j8 install

cd $root
git clone git@github.com:SCOREC/pumi-pic.git
cd pumi-pic
git checkout cabm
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
  -DCabana_PREFIX=$cab  \
  -DEnGPar_PREFIX=$engpar  \
  -DENABLE_CABANA=on \
  -DCMAKE_INSTALL_PREFIX=$PWD/install
make VERBOSE=1 -j8 install
ctest  # some of the particle structs tests are failing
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

Note, the following pumipic ctests are failing:

```
The following tests FAILED:
         18 - test_structures_small (Child aborted)
         19 - test_structures_small_4 (Failed)
         20 - test_structures_4 (Failed)
         21 - test_structures_empty (Failed)
         22 - test_structures_noptcls (Failed)
Errors while running CTest
```


## develop

To resume work on pumipic run the following commands to setup your environment:

```
cd pumipic_Cabm
source envRhel7_turing.sh
```

Note, `envRhel7_turing.sh` **MUST** be sourced from the top-level work directory (`pumipic_Cabm`).

**Always do this before either of the following steps.**

### C++ source changes only

Assuming changes existing pumipic C++ source/header files were made you can just run make as follows:

```
cd build-pumipic-*/ #the machine name will be in the directory name
make
```

### CMake changes

If CMake files were changed (i.e., to add new C++ source files) then you should delete the contents of the build directory (`rm -rf build-pumipic-*`), then rerun cmake, and make:

```
cd $pumipic/..
cmake ../pumi-pic/  \
  -DCMAKE_CXX_COMPILER=mpicxx  \
  -DIS_TESTING=ON  \
  -DPS_IS_TESTING=ON  \
  -DTEST_DATA_DIR=../pumi-pic/pumipic-data  \
  -DOmega_h_PREFIX=$oh  \
  -DKokkos_PREFIX=$kk  \
  -DCabana_PREFIX=$cab  \
  -DEnGPar_PREFIX=$engpar  \
  -DENABLE_CABANA=on \
  -DCMAKE_INSTALL_PREFIX=$PWD/install
make VERBOSE=1 -j8
```

