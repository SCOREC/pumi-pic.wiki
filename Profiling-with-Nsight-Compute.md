These instructions describe how to run the Nvidia NSight Compute profiling tool on AiMOS.

In the description below `application` refers to the code that is being run under NSight Compute to understand its performance.

NSight Compute has a graphical interface, `ncu-ui`, which runs on your local system and displays performance information of the application being tested, and a command line interface, `ncu`, that runs on the compute nodes of the system where the application being tested runs (i.e., AiMOS).

Documentation: https://docs.nvidia.com/nsight-compute/NsightCompute/index.html
- list of available metrics to collect: https://docs.nvidia.com/nsight-compute/ProfilingGuide/index.html#sections-and-rules
- command line interface documentation: https://docs.nvidia.com/nsight-compute/NsightComputeCli/index.html

NERSC Tutorial on Perlmutter: 



## Build Kokkos-Tools