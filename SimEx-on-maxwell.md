# Installation
SimEx for python3.4 is installed under /data/netapp/s2e/simex. Every maxwell user should be able to 

    >>> from SimEx import *

# Activation
Follow these steps:

    $> module load intel/2018
    $> source `which compilervars.sh` intel64
    $> module load mpi/openmpi-x86_64
    $> module load python3/3.4
    $> module load esther
    $> source /data/netapp/s2e/simex/bin/simex_vars.sh

Then check your active SimEx environment with

    $> python
    >>> from SimEx import *

If this returns without error (warnings ok), you're all set.

# jupyter-notebooks
In order to run SimEx simulations in a jupyter-notebook on your desktop pc or laptop but have the kernel run on a maxwell compute node, we recommend the following setup:

## Login to maxwell and allocate the compute resource (One node on partition exfel for 1 day, adjust according to your needs)
    
    $> screen -R -D
    $> salloc -N1 -pexfel -t1-0
    $> ssh max-exfl080

## On the compute node, activate your SimEx environment (see above https://github.com/eucall-software/simex_platform/wiki/_new#activation)
    
    $>  