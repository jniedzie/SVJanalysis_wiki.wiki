# Overview

## Programming language, packages and environments
The repository is based on Python 3. It was developed using Python 3.8.    
Most of the analysis stages are performed using `awkward-array` (aka `ak`), and packages based on `ak`, such as `uproot` and `coffea`.     
The Machine Learning (ML) framework included in this repo is based on tensorflow.

To run the different workflow stages to prepare `PFNanoAODSuper` (see below) and running the ML framework, we recommend creating a Python virtual environment. Instructions can be found at [Creating-SVJ-virtual-environment](Creating-SVJ-virtual-environment).    

## Preparation of analysis files
This framework produces/converts, reads and analyses ROOT NTuples in the PFNanoAOD_106X_v02 format.   
Some minimal new information are added to PFNanoAOD (cross-section, transverse mass, substructure variables, ...) before pre-selection.   
PFNanoAOD are then skimmed and many new branches are added to produce analysis files dubbed `PFNanoAODSuper`.    

## Analysis
`PFNanoAOD` files can be then be read to:
* produce 1D and 2D histograms
* make stack plots
* train models defined in the ML framework.    

## Batch submission
Any code can be run interactively or jobs can be sent using [SLURM](https://wiki.chipp.ch/twiki/bin/view/CmsTier3/SlurmUsage) from the PSI T3 `t3ui02.psi.ch` or [HTCondor](https://batchdocs.web.cern.ch/local/index.html) from `lxplus`. In any directory, you will find:
* `run*.sh` which is an example command line to run the code interactively
* `batch/` directory with all information for submitting jobs (more information at ???)


# Workflow

## Obtaining PFNanoAOD
* If your input files are Delphes files, then it can be converted to PFNanoAOD using the [converter to PFNanoAOD](Conversion-to-PFNanoAOD)
* If your input files are CMSSW MiniAOD, then you can produce PFNanoAOD using the [PFNanoAOD production code](PFNanoAOD-production-from-CMSSW-MiniAOD)

## Addition of minimal information before pre-selection
Some minimal information is first added to the PFNanoAOD before pre-selection.   
This currently done by a [PFNanoAODExtensionProducer](Extending-PFNanoAOD-with-minimal-information) but will be soon superseded by a generalisation of [branchesProducer](Producing-branches).

## Pre-selection
Pre-selection is done in [preSelection](Making-pre-selection).

## Addition of new variables
New variables, such as `ptD`, `EFPs`, `MT` are added as new branches to the `Events` tree by the [branchesProducer](Producing-branches).

## Making plots
### Histogram production
1D and 2D histograms can be produced using the [1D and 2D histogram producers](Producing-histograms).

### Drawing plots
Stacked plots can be made following instructions in [Plotting-tools](Plotting-tools).