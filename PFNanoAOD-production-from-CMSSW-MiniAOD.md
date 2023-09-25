### Prerequisites
Read instructions at [CMSSW at PSI T3](CMSSW-at-PSI-T3).

### Setup
Go to the production directory and set it up:
```
cd PFNanoAODProduction/
source setup.sh
```

The `setup.sh` script:
* installs a CMSSW release
* clones the required repositories
* copies additional files for custom PFNanoAOD production (FatJet reclustering)
* compiles the source code

### PFNanoAOD production
Use the jobSubmitter (example [here](https://github.com/jniedzie/SVJanalysis_wiki/wiki/Submitting-jobs)) to run the production. Before, you will have to:

1. Make the list of MiniAOD files to process ([example](https://github.com/eth-svj/SVJanalysis/blob/main/jobSubmitter/inputFilesLists/examples/PFNanoAODProduction/QCD_pt-300to470GeV.txt)). To find the list of files for a given sample, use `dasgoclient` from a CMSSW area, e.g., to locate the list of files corresponding to the QCD_Pt_1000to1400_TuneCP5_13TeV_pythia8/RunIISummer20UL18MiniAODv2-106X_upgrade2018_realistic_v16_L1v1-v1 MINIAOD sample use:
```
dasgoclinet -query "file dataset=/QCD_Pt_1000to1400_TuneCP5_13TeV_pythia8/RunIISummer20UL18MiniAODv2-106X_upgrade2018_realistic_v16_L1v1-v1/MINIAODSIM"
```
2. Find the `era` and `conditions` for your MiniAODs (check [here](https://gitlab.cern.ch/cms-nanoAOD/nanoaod-doc/-/wikis/Releases/NanoAODv9)) and add them to the flags in the config ([example](https://github.com/eth-svj/SVJanalysis/blob/main/jobSubmitter/configs/examples/producePFNanoAOD.py#L121-L122)).