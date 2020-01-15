# slurm job using Spectrum MPI

## slurm submission script

Create a script `submitAimos.sh` with the following contents.

```
#!/bin/bash
nodes=$1
sbatch -N $nodes -n $((nodes*6)) -t 10 --gres=gpu:6 ./runAimos.sh
```

## slurm job script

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

## submit a job 

Run on N nodes with 6 processes per node.

```
./submitAimos.sh N
```