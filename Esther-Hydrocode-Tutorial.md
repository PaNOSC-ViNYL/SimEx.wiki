# Esther Hydrocode Tutorial
## Overview
User tutorial / information for the hydrocode simulations package of Simex, currently utilising the Esther 1-D hydrocode program (that can be obtained upon request).

## Table of contents
1.	Introduction
2.	Parameters


## Introduction
The Esther hydrocode SIMEX package consists of the following python scripts:
* Calculators/EstherExperimentConstruction.py
* Calculators/EstherPhotonMatterInteractor.py
* Parameters/EstherPhotonMatterInteractorParameters.py
* Utilities/RadHydroAnalysis.py
* Utilities/hydro_txt_to_opmd.py

Limitations to target complexity (currently just simple ablator/sample or ablator/sample/window geometries).

## Parameters
The current version allows the creation of simple target configurations, as described above. The parameters can be set for the first time using the EstherExperimentConstruction.py calculator, which calls upon the parameters class to create the Esther input file.

The materials currently available are listed below with their long name; the long name must be used when setting the material choice (e.g. sample="Iron"). 

* Aluminium
* Berylium
* CH
* Chromium
* Cobalt
* Copper
* Diamond
* Gold
* Iron
* Iron2*
* Kapton
* Lead
* LiF
* Magnesium
* Molybdenum
* Mylar
* Nickel
* Quartz
* Silicon
* SiliconOxide
* Silver
* Tantalum
* Tin
* Titanium
* Tungsten
* Vanadium
* Water

*2 sesame EOS tables exist for iron.
