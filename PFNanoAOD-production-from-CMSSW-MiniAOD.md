### Prerequisites
On PSI T3, make sure you have the following lines in your `~/.bashrc` or `~/.bash_profile`:
```
source /cvmfs/cms.cern.ch/cmsset_default.sh
export CMSSW_GIT_REFERENCE=/cvmfs/cms.cern.ch/cmssw.git.daily
```
This is needed for `cmsrel` and `scram` to be defined. If you work from another host or want to check this worked well, check:
```
which cmsrel
which scram
```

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
To produce PFNanoAOD:
0. Go to the CMSSW_XXX/src/ and run `cmsenv` to setup the environment,
1. Go to `submission_code/batch/`
2. Run `mkdir -p inputFilesList` to create directory for input files lists, if it doesn't exist,
3. Add the list of MiniAOD files for which to produce PFNanoAOD in `inputFilesList/` (write the redirector)
4. Find the `era` and `conditions` for your MiniAODs (check [here](https://gitlab.cern.ch/cms-nanoAOD/nanoaod-doc/-/wikis/Releases/NanoAODv9))
5. Open `submitJobs.sh` and add/update one of the loops written there to run over your list of files with the correct `era` and `conditions`.