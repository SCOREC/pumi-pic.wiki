https://github.com/SCOREC/GITR.git

after cloning it, checkout branch: gopan-gpu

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
    .......

 ```

***

### Steps to Run
* Copy input directory containing GITR input files that Tim sent us, to the current directory.
* Copy geometry.cfg file that was created by GITRm.
* Edit gitrInput.cfg within ./input folder to match with that in makeGITRblockade.sh.
* Edit the geometry file name in gitrInput.cfg to use the one created by GITRm.
 
```
mkdir output

# Then, to run it:

./GITR  &> log

* Look for the geometry NC file in output directory, in order to create legacy VTK GITR mesh. 

```

For all time step histories, use:
trackSubSampleFactor=1 in diagnostics 

For hash values, use 2 and use the previous hash files.

```
        GEOM_HASH=2;
        GEOM_HASH_SHEATH=2;
```

Previous hash files, to be put in input directory:
```
 /lore/gopan/gitrINPUT/pisces_input_Tim_highFlux_oct10-2019/geomHash_sheath.nc
 /lore/gopan/gitrINPUT/pisces_input_Tim_highFlux_oct10-2019/geomHash0.nc

```
There is a problem with the netcdf file creation for the hashes. Until it is fixed, when a new 
geometry is used, the above hash values to be 0, which is to use run-time brute-force. 
It will take hours to run.
