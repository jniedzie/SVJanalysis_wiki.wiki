To use CMSSW on PSI T3, make sure you have the following lines in your `~/.bashrc` or `~/.bash_profile`:
```
source /cvmfs/cms.cern.ch/cmsset_default.sh
export CMSSW_GIT_REFERENCE=/cvmfs/cms.cern.ch/cmssw.git.daily
```
This is needed for `cmsrel` and `scram` to be defined. If you work from another host or want to check this worked well, check:
```
which cmsrel
which scram
```