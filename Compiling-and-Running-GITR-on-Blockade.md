https://github.com/kumargp/GITR.git

after cloning it, checkout branch: gopan-blockade

*env_gitr_blockade.sh*

```
module load gcc
module load mpich
module load cmake
module load netcdf
ncxx=/lore/gopan/install/build-netcdfcxx431/install
#export NETCDF_PREFIX=$ncxx
export NetCDF_PREFIX=$ncxx
export CMAKE_PREFIX_PATH=$ncxx:$CMAKE_PREFIX_PATH
cuda=/usr/local/cuda-10.1
export THRUST_INCLUDE_DIR=$cuda/include
export PATH=$cuda/bin:$PATH
export LD_LIBRARY_PATH=$cuda/lib64:$LD_LIBRARY_PATH
```

### Compile

```
mkdir buildGitr (1st time)
cd buildGitr
source env_gitr_blockade.sh
# Edit makeGITRblockade.sh file to select configuration settings
./makeGITRblockade.sh  ../GITR   # github clone directory
make -j 8
# This will create executable named GITR in the current directory
```

### Steps to Run
```
# Copy input directory containing GITR input files that Tim sent us, to the current directory.

# Edit gitrInput.cfg within ./input folder to match with that in makeGITRblockade.sh

mkdir output

# Then, to run it:

./GITR  &> log

```

***

```
# file: makeGITRblockade.sh
GEOM_HASH =1 for creating hash files and using it. if 2, then file is searched in input dir.
If 3, then no hashing is used ?

#!/bin/bash

src=$1

export  NETCDFLIB=netcdf
export  NETCDFLIB_CPP=libnetcdf-cxx4.so
NETCDF_CXX4_ROOT=$NetCDF_PREFIX
libconfig=/lore/gopan/install/libconfig-1.7.2/install


cmake \
   -DLIBCONFIGPP_INCLUDE_DIR=$libconfig/include \
   -DLIBCONFIGPP_LIBRARY=$libconfig/lib/libconfig++.so \
   -DLIBCONFIGPP_LIBRARIES=$libconfig/lib/libconfig++.so \
   -DTHRUST_INCLUDE_DIR=$THRUST_INCLUDE_DIR \
   -DNETCDF_CXX_LIBRARIES=$NETCDF_CXX4_ROOT/lib64/$NETCDFLIB_CPP \
   -DNETCDF_INCLUDE_DIRS=$NETCDF_ROOT/include \
   -DNETCDF_CXX_INCLUDE_DIR=$NETCDF_CXX4_ROOT/include \
    -DUSE_CUDA=1 \
    -DUSEMPI=0 \
    -DUSE_MPI=1 \
    -DUSE_OPENMP=0 \
    -DUSE_BOOST=0 \
    -DUSEIONIZATION=1 \
    -DUSERECOMBINATION=1 \
    -DUSEPERPDIFFUSION=0 \
    -DUSEPARDIFFUSION=0 \
    -DUSECOULOMBCOLLISIONS=0 \
    -DUSEFRICTION=0 \
    -DUSEANGLESCATTERING=0 \
    -DUSEHEATING=0 \
    -DUSETHERMALFORCE=0 \
    -DUSESURFACEMODEL=0 \
    -DUSESHEATHEFIELD=1 \
    -DBIASED_SURFACE=1 \
    -DUSEPRESHEATHEFIELD=1 \
    -DBFIELD_INTERP=0 \
    -DLC_INTERP=0 \
    -DGENERATE_LC=0 \
    -DEFIELD_INTERP=0 \
    -DPRESHEATH_INTERP=0 \
    -DDENSITY_INTERP=2 \
    -DTEMP_INTERP=2 \
    -DFLOWV_INTERP=0 \
    -DGRADT_INTERP=0 \
    -DODEINT=0 \
    -DFIXEDSEEDS=0 \
    -DPARTICLESEEDS=1 \
    -DGEOM_TRACE=0 \
    -DGEOM_HASH=2 \
    -DGEOM_HASH_SHEATH=2 \
    -DPARTICLE_TRACKS=1 \
    -DPARTICLE_SOURCE_SPACE=0 \
    -DPARTICLE_SOURCE_ENERGY=0 \
    -DPARTICLE_SOURCE_ANGLE=0 \
    -DPARTICLE_SOURCE_FILE=1 \
    -DSPECTROSCOPY=0 \
    -DUSE3DTETGEOM=1 \
    -DFLUX_EA=1 \
    -DUSECYLSYMM=1 \
    -DUSEFIELDALIGNEDVALUES=0 \
    -DFORCE_EVAL=0 \
    -DCHECK_COMPATIBILITY=1 \
    -DUSE_SORT=0 \
    $src
```
