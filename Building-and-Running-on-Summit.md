## Setup

Create a file `envGnu74.sh` with the following contents:

```
module swap xl gcc/7.4.0
module load cuda/10.1.168
module load cmake

kk=/path/to/kokkos/install
kksrc=/path/to/kokkos/src
omega_h=/path/to/omegah/install
export CMAKE_PREFIX_PATH=$kk:$omega_h:$CMAKE_PREFIX_PATH
export OMPI_CXX=$kksrc/bin/nvcc_wrapper #spectrum is based on openmpi
export PATH=$CUDA_DIR/bin:$PATH
export LD_LIBRARY_PATH=$CUDA_DIR/lib64:$LD_LIBRARY_PATH
```

Edit the `kk`, `kksrc`, and `omega_h` vars.

Make the changes to your environment:

```
source envGnu74.sh
```

## Run CMake and Make

Create a file named `doConfigSummit.sh` with the following contents:

```
#!/bin/bash
[ $# -ne 2 ] && echo "Usage: $0 <path to source> <path to particle structures install >" && exit 1
src=$1
ps=$2

export CMAKE_PREFIX_PATH=$CMAKE_PREFIX_PATH:$ps

cmake $src \
      -DCMAKE_CXX_COMPILER=mpiCC \
      -DCMAKE_BUILD_TYPE=Release \
      -DIS_TESTING=ON \
      -DTEST_DATA_DIR=$src/pumipic-data
```

Make it executable:

```
chmod +x doConfigSummit.sh
```

Create a build directory and run CMake and Make:

```
mkdir build-pumipic-gcc74
cd !$
/path/to/doConfigSummit.sh /path/to/pumi-pic/source /path/to/particle-structures/install
make -j 16
```

## Run

`cd` to a work directory that is writeable from the compute nodes:

```
cd /gpfs/alpine/scratch/<your user name>/<project id>
```

Create a submission script named 'submitPPS.sh` with the following contents:

```
#!/bin/bash
bsub -J pps -P phy122 -W 10 -nnodes $1 -env "all, MY_NODES=$1" -q batch < runPPS.sh
```
Make it executable:

```
chmod +x submitPPS.sh
```

Create a run script named 'runPPS.sh' with the following contents:

```#!/bin/bash

bin=/path/to/build-pumipic-gcc74/test/pseudoPushAndSearch
meshdir=/path/to/pumipic-data

module swap xl gcc/7.4.0
module load cuda/10.1.168

tasks=$((MY_NODES*1))
jsrArgs="--tasks_per_rs 1 --nrs ${tasks} --gpu_per_rs 1 --cpu_per_rs 1"
set -x
jsrun $jsrArgs $bin \
    --kokkos-threads=1 \
    ${meshdir}/pisces/gitr.msh ignored 200 5 -0.5 0.8 0 \
    &> pps_n${MY_NODES}t${tasks}.${LSB_JOBID}.out
set +x
```

Submit the job to run on one node with one process using one GPU:

```
./submitPPS.sh 1
```



