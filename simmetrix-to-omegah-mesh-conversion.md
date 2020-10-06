The following instructions apply to the SCOREC RedHat 7 `blockade` system.

## Connect to blockade

```
ssh blockade
```

## Create a development directory

```
mkdir ~/develop
cd !$
```

## Setup the environment

Place the following  commands into a script `setup.sh`:

```
export root=~/develop # This is the directory containing the kokkos and omega_h repos as subdirs
module unuse /opt/scorec/spack/lmod/linux-rhel7-x86_64/Core
module use /opt/scorec/spack/v0132/lmod/linux-rhel7-x86_64/Core
module load gcc mpich cmake parmetis zoltan gdb simmetrix-simmodsuite/15.0-200714-x7ycno2
export kk=$root/kokkos-install   # This is where kokkos will be (or is) installed
export oh=$root/omega_h-install  # This is where omega_h will be (or is) installed
cuda=/usr/local/cuda-10.1
export PATH=$cuda/bin:$PATH
export LD_LIBRARY_PATH=$cuda/lib64:$LD_LIBRARY_PATH
export CMAKE_PREFIX_PATH=$kk:$oh:$CMAKE_PREFIX_PATH
export MPICH_CXX=$root/kokkos/bin/nvcc_wrapper
```

`source` the `setup.sh` script to apply the enviroment changes to the current shell

```
source setup.sh
```

**Run this command every time you create a new shell on `blockade` (i.e., you logged in) and will use that shell for compiling.**

## Kokkos

Build Kokkos with the serial and CUDA backends with debugging (bounds checking) and profiling (integration with kokkos-tools) enabled.

Clone the repo, run cmake, then build and install.

```
cd $root
git clone git@github.com:kokkos/kokkos.git
cd kokkos
git checkout 2.9.00
cd -
mkdir build-kokkos-cuda-debug-profile-rhel7
cd !$
cmake ../kokkos -DCMAKE_CXX_COMPILER=$root/kokkos/bin/nvcc_wrapper -DCMAKE_CXX_FLAGS= -DKOKKOS_ARCH=Turing75 -DKOKKOS_ENABLE_SERIAL=ON -DKOKKOS_ENABLE_OPENMP=off -DKOKKOS_ENABLE_CUDA=on -DKOKKOS_ENABLE_CUDA_LAMBDA=on -DKOKKOS_ENABLE_DEBUG=on -DKOKKOS_ENABLE_PROFILING=on -DCMAKE_INSTALL_PREFIX=$kk 
make install -j8
```

## Omega_h

Clone the repo, run cmake, then build and install.

```
cd $root
git clone git@github.com:SCOREC/omega_h.git
cd omega_h
git checkout cws/meshSimReader
cd -
mkdir build-omegah-cuda-rhel7
cd !$
cmake ../omega_h/ -DCMAKE_INSTALL_PREFIX=$oh -DBUILD_SHARED_LIBS=OFF -DOmega_h_USE_CUDA=on -DOmega_h_CUDA_ARCH=sm_75 -DOmega_h_USE_MPI=on -DCMAKE_CXX_COMPILER=`which mpicxx` -DOmega_h_USE_Kokkos=ON -DOmega_h_USE_SimModSuite=ON -DSIM_MPI=mpich3.3.1 -DKokkos_PREFIX=$kk/lib/CMake/
make install -j8 # this takes a few minutes
```

# Simmetrix Conversion to Omega_h

## Setup the environment

```
source ~/develop/setup.sh
```

## Download test meshes

```
cd $root
git clone git@github.com:SCOREC/pumi-meshes.git
```

## Convert from Simmetrix to Omega_h

We will convert a simmetrix `.sms` mesh file to an omega_h `.osh` file.

```
cd $root
mkdir runSimToOsh
cd !$
$root/omega_h-install/bin/meshsim2osh $root/pumi-meshes/upright/67k.sms $root/pumi-meshes/upright/upright.smd 67k.osh
```

If all goes well `wrote mesh 67k.osh` will be written to `stdout` (i.e., the shell).

## Convert from Omega_h to VTU for reading in Paraview

To visualize the mesh we need to convert the omega_h `.osh` file to a format Paraview supports.

```
cd $root
mkdir runSimToOsh
cd !$
$root/omega_h-install/bin/osh2vtk 67k.osh 67k.vtk
```

Upon success, the directory `67k.vtk` will be created.