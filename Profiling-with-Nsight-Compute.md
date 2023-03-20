These instructions describe how to run the Nvidia NSight Compute profiling tool on AiMOS.

In the description below `application` refers to the code that is being run under NSight Compute to understand its performance.

NSight Compute has a graphical interface, `ncu-ui`, which runs on your local system and displays performance information of the application being tested, and a command line interface, `ncu`, that runs on the compute nodes of the system where the application being tested runs (i.e., AiMOS).

## Documentation

Manual: https://docs.nvidia.com/nsight-compute/NsightCompute/index.html
- list of available metrics to collect: https://docs.nvidia.com/nsight-compute/ProfilingGuide/index.html#sections-and-rules
- command line interface documentation: https://docs.nvidia.com/nsight-compute/NsightComputeCli/index.html

Guided Analysis Video: https://www.youtube.com/watch?v=04dJ-aePYpE
- Other videos are available here: https://developer.nvidia.com/nsight-compute-videos

NERSC Tutorial on Perlmutter: https://www.nersc.gov/users/training/events/nsight-systems-and-nsight-compute-profiling-workshop-aug2022/
- Note, sections of this tutorial provide Perlmutter specific instructions that will not apply to AiMOS


## Build Kokkos-Tools

## Create SLURM scripts

## Run job

## Load files into NSight Compute GUI

