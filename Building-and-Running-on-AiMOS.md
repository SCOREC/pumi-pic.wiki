The following instructions apply to the CCI AiMOS 7 system with NVIDIA V100 GPUs.

## Setup the environment

For simplicity, the instructions assumed that the repos and build directories are in your `~/barn` directory.

```
export root=~/barn
module load gcc/7.4.0/1 spectrum-mpi/10.3 cmake
build=build-dcs-gcc74
export kk=$root/${build}-kokkos/install
export oh=$root/${build}-omegah/install
export pp=$root/${build}-pumipic/install
cuda=/usr/local/cuda-10.1
export PATH=$cuda/bin:$PATH
export LD_LIBRARY_PATH=$cuda/lib64:$LD_LIBRARY_PATH
export CMAKE_PREFIX_PATH=$kk:$oh:$pp:$CMAKE_PREFIX_PATH
export OMPI_CXX=$root/kokkos/bin/nvcc_wrapper
```

## Kokkos
Build Kokkos with the serial and CUDA backends with debugging (bounds checking) and profiling (integration with kokkos-tools) enabled.

Clone the repo, run cmake, then build and install.

```
git clone https://github.com/kokkos/kokkos.git
cd kokkos
git checkout 2.9.00
cd -
mkdir -p $kk
cd !$/..
cmake3 ../kokkos -DCMAKE_CXX_COMPILER=$1/bin/nvcc_wrapper \
-DKOKKOS_ARCH=Volta70 -DKOKKOS_ENABLE_SERIAL=ON \
-DKOKKOS_ENABLE_OPENMP=off -DKOKKOS_ENABLE_CUDA=on \
-DKOKKOS_ENABLE_CUDA_LAMBDA=on -DKOKKOS_ENABLE_DEBUG=on \
-DKOKKOS_ENABLE_PROFILING=on -DCMAKE_INSTALL_PREFIX=$kk
make install -j8
```

## Omega_h

Clone the repo, run cmake, then build and install.

```
git clone https://github.com/SNLComputation/omega_h.git
cd omega_h
git checkout v9.29.2
cd -
mkdir $oh
cd !$/..
cmake3 ../omega_h -DCMAKE_INSTALL_PREFIX=$oh -DBUILD_SHARED_LIBS=OFF \
-DOmega_h_USE_CUDA=on -DOmega_h_CUDA_ARCH=sm_70 -DOmega_h_USE_MPI=on \
-DCMAKE_CXX_COMPILER=`which mpicxx` -DOmega_h_USE_Kokkos=ON \
-DKokkos_PREFIX=$kk/lib/CMake/
make install -j8 # this takes a few minutes
```

## PUMIPic
Clone the repo, run cmake, then build.

```
git clone https://github.com/SCOREC/pumi-pic.git
cd pumi-pic
git clone https://github.com/SCOREC/pumipic-data.git
cd -
mkdir $pp
cd !$
cmake3 ../pumi-pic -DCMAKE_CXX_COMPILER=mpicxx -DIS_TESTING=ON \
-DPS_IS_TESTING=ON -DTEST_DATA_DIR=../pumi-pic/pumipic-data \
-DOmega_h_PREFIX=$oh -DCMAKE_INSTALL_PREFIX=$pp
make install -j8
```
## Run using Spectrum MPI

### Slurm submission script

Create a script `submitAimos.sh` with the following contents.

```
#!/bin/bash
nodes=$1
ppn=$2
sbatch -N $nodes -n $((nodes*ppn)) -t 10 --gres=gpu:$ppn ./runAimos.sh
```

### Slurm job script

Create a script `runAimos.sh` with the following contents, then make it executable `chmod +x runAimos.sh`.

```
#!/bin/bash -x 
if [ "x$SLURM_NPROCS" = "x" ] 
then
  if [ "x$SLURM_NTASKS_PER_NODE" = "x" ] 
  then
    SLURM_NTASKS_PER_NODE=1
  fi
  SLURM_NPROCS=`expr $SLURM_JOB_NUM_NODES \* $SLURM_NTASKS_PER_NODE`
else
  if [ "x$SLURM_NTASKS_PER_NODE" = "x" ]
  then
    SLURM_NTASKS_PER_NODE=`expr $SLURM_NPROCS / $SLURM_JOB_NUM_NODES`
  fi
fi

srun hostname -s | sort -u > /tmp/hosts.$SLURM_JOB_ID
awk "{ print \$0 \"-ib slots=$SLURM_NTASKS_PER_NODE\"; }" /tmp/hosts.$SLURM_JOB_ID >/tmp/tmp.$SLURM_JOB_ID
mv /tmp/tmp.$SLURM_JOB_ID /tmp/hosts.$SLURM_JOB_ID

module load spectrum-mpi

bin=/path/to/your/executable
mpirun -hostfile /tmp/hosts.$SLURM_JOB_ID -np $SLURM_NPROCS $bin

rm /tmp/hosts.$SLURM_JOB_ID
```

### Submit a job 

Run on 2 nodes with 6 processes per node; a total of 12 processes.

```
./submitAimos.sh 2 6
```