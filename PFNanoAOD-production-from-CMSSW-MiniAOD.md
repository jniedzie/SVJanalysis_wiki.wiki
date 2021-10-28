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

To produce PFNanoAOD:
1. Go to `batch/`
1. Add the list of MiniAOD files for which to produce PFNanoAOD in `inputFilesList/` (write the redirector)
1. Find the `era` and `conditions` for your MiniAODs
1. Open `submit.sh` and add/update one of the loops written there to run over your list of files with the correct `era` and `conditions`.