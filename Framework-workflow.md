# Overview

## Preparation of analysis files
This framework produces/converts, reads and analyses ROOT NTuples in the PFNanoAOD_106X_v02 format.   
Some minimal new information are added to PFNanoAOD (cross-section, transverse mass, substructure variables, ...) before pre-selection.   
PFNanoAOD are then skimmed and many new branches are added to produced analysis files dubbed `PFNanoAODSuper`.    
All this processing is done using `awkward-array` (aka `ak`) and packages based on `ak`, such as `uproot` and `coffea`.     

## Analysis
PFNanoAODSuper can be then be read to:
* produce 1D and 2D histograms
* train models defined in the ML framework.    

## Batch submission
Any code can be run interactively or jobs can be sent using [SLURM](https://wiki.chipp.ch/twiki/bin/view/CmsTier3/SlurmUsage) from the PSI T3 `t3ui02.psi.ch` or [HTCondor](https://batchdocs.web.cern.ch/local/index.html) from `lxplus`. In any directory, you will find:
* `runXYZ.sh` which is an example command line to run the code interactively
* `batch/` directory with all information for submitting jobs (more information at ???)

# Workflow
## Obtaining PFNanoAOD
* If your input files are Delphes files, then it can be converted to PFNanoAOD using [convertToPFnano](https://github.com/jniedzie/SVJanalysis/tree/main/convertToPFNano)
* If your inout files are CMSSW mini AOD, then you can produce PFNanoAOD using [PFNanoAODProduction](https://github.com/jniedzie/SVJanalysis/tree/main/PFNanoAODProduction)

## Addition of minimal information before pre-selection
Some minimal information is first added to the PFNanoAOD before pre-selection.   
This currently done by [PFNanoAODExtensionProducer](https://github.com/jniedzie/SVJanalysis/tree/main/PFNanoAODExtensionProducer) but will be soon superseded by a generalisation of [branchesProducer](https://github.com/jniedzie/SVJanalysis/tree/main/branchesProducer).

## Pre-selection
Pre-selection is done in [preSelection](https://github.com/jniedzie/SVJanalysis/tree/main/preSelection).

## Addition of new variables
New variables, such as `ptD`, `EFPs`, `MT` are added as new branches to the `Events` tree by the [branchesProducer](https://github.com/jniedzie/SVJanalysis/tree/main/branchesProducer).

## Histogram production
1D and 2D histograms can be produced using [TO DO](?).