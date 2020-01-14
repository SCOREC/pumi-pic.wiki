## slurm job script

THIS IS INCOMPLETE

```
#!/bin/bash
#SBATCH -t MAX_JOB_TIME_IN_MINUTES
#SBATCH --partition dcs
#SBATCH --gres=gpu:6

module load gcc/7.4.0-1 spectrum-mpi cuda/10.2

srun hostname -s > hosts.$SLURM_JOB_ID
if [ "x$SLURM_NPROCS" = "x" ] 
then
  if [ "x$SLURM_NTASKS_PER_NODE" = "x" ] 
  then
    SLURM_NTASKS_PER_NODE=1
  fi  
  SLURM_NPROCS=`expr $SLURM_JOB_NUM_NODES \* $SLURM_NTASKS_PER_NODE`
fi

bin=/path/to/your/executable

mpirun -hostfile hosts.$SLURM_JOB_ID -np $SLURM_NPROCS \
    $bin/exEngparSplitp
```