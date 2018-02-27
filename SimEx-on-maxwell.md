# Installation
SimEx for python3.4 is installed under /data/netapp/s2e/simex. Every maxwell user should be able to 

    >>> from SimEx import *

Make sure you fulfill all python requirements. Check [https://github.com/eucall-software/simex_platform/blob/master/requirements.txt](https://github.com/eucall-software/simex_platform/blob/master/requirements.txt). You can download that file and run pip against it.

    $> pip3.4 install -r requirements.txt --upgrade --user

# Activation
Download the [simex modulefile](https://gist.github.com/CFGrote/1d4b0acbc8ff7d0e545266f6f3838ec0#file-simex-modulefile) e.g. to your $HOME directory.

    $> cd
    $> wget https://gist.github.com/CFGrote/1d4b0acbc8ff7d0e545266f6f3838ec0#file-simex-modulefile
    

    $> module load intel/2018
    $> source `which compilervars.sh` intel64
    $> module load mpi/openmpi-x86_64
    $> module load python3/3.4
    $> module load esther
    $> source /data/netapp/s2e/simex/bin/simex_vars.sh

The problem (and I have not found a better solution than below) is that the loading of mpi/openmpi... inserts
some python2.7 paths into $PYTHONPATH. This will cause exceptions when python3 loads mpi4py during a simulation.
My current workaround is to remove `/usr/lib64/python2.7/site-packages/openmpi` from your $PYTHONPATH "by hand" i.e. run

    $> echo $PYTHONPATH

copy the returned string, remove the `/usr/lib64/python2.7/site-packages/openmpi` from it and issue 

    $> export PYTHONPATH=...

with all *but* the `/usr/lib64/python2.7/site-packages/openmpi` entry.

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

## On the compute node, activate your SimEx environment 
See [Activation](#activation).

## Launch jupyter notebook on dedicated port (pick your port number). 

    $> jupyter-notebook-3.4 --no-browser --port=12345

*Note down the returned notebook URL*. You can now return to the login node. Since you logged into the compute node in a screen session, you can simply press and hold ctrl, press and release a, press and release d. To resume the screen session and go back to the compute node, 

    $> screen -r

## On your desktop or laptop: Setup a ssh tunnel (works from within DESY network, otherwise go through bastion).
   
    $> ssh -f -N -L12345:localhost:12345 max-exfl080 (adjust port number and compute node hostname)
  
Then launch your favourite web browser and navigate to the notebook URL which you noted down in the previous step.