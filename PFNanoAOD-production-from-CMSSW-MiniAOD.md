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

1. Make the list of MiniAOD files to process ([example](https://github.com/eth-svj/SVJanalysis/blob/main/jobSubmitter/inputFilesLists/examples/PFNanoAODProduction/QCD_pt-300to470GeV.txt))
2. Find the `era` and `conditions` for your MiniAODs (check [here](https://gitlab.cern.ch/cms-nanoAOD/nanoaod-doc/-/wikis/Releases/NanoAODv9)) and add them to the flags in the config ([example](XXX))