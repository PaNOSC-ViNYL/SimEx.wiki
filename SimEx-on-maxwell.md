# Installation
SimEx for python3.4 is installed under /data/netapp/s2e/simex. Every maxwell user should be able to 

    >>> from SimEx import *

Make sure you fulfill all python requirements. Check [https://github.com/eucall-software/simex_platform/blob/master/requirements.txt](https://github.com/eucall-software/simex_platform/blob/master/requirements.txt). You can download that file and run pip against it.

    $> pip3.4 install -r requirements.txt --upgrade --user

# Activation
Download the [simex modulefile](https://gist.github.com/CFGrote/1d4b0acbc8ff7d0e545266f6f3838ec0#file-simex-modulefile) e.g. to your $HOME directory and load the module.

    $> cd
    $> wget https://gist.github.com/CFGrote/1d4b0acbc8ff7d0e545266f6f3838ec0/raw/811927cf3b75b9c39724e22b8b581a4496488143/simex.modulefile
    $> module load $HOME/simex.modulefile

Besides setting the paths to the simex installation, a couple of other modules are loaded. In particular the module python3/3.4. Henceforth, the command `python` will be linked to `python3.4`, so beware ...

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
    
    $> module load $HOME/simex.modulefile


## Launch jupyter notebook on dedicated port (pick your port number). 

    $> jupyter-notebook-3.4 --no-browser --port=12345

*Note down the returned notebook URL*. You can now return to the login node. Since you logged into the compute node in a screen session, you can simply press and hold ctrl, press and release a, press and release d. To resume the screen session and go back to the compute node, 

    $> screen -r

## On your desktop or laptop: Setup a ssh tunnel (works from within DESY network, otherwise go through bastion).
   
    $> ssh -f -N -L12345:localhost:12345 max-exfl080 (adjust port number and compute node hostname)
  
Then launch your favourite web browser and navigate to the notebook URL which you noted down in the previous step.