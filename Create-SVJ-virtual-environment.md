This page explains how to create a virtual environment to run the framework stages from `PFNanoAOD` conversion till `PFNanoAODSuper` production, before use with the ML framework.

### Install `conda`
We recommend creating a virtual environment with Coffea run Coffea-based code in this repository. `conda` is already installed on `lxplus` machines, but this is not the case at `t3ui01.psi.ch`         
If you need to install `conda`, go to https://conda.io/projects/conda/en/latest/user-guide/install/linux.html#installing-on-linux and follow instructions there. At PSI T3, because your home has limited storage, you can install `conda` in `/work/<username>/anaconda3`.

### Create virtual environment
You can run the following commands or write them to `makeSVJEnv.sh` and `source makeSVJEnv.sh`.
```bash
prefix=${PWD}/svj

echo -e "\n=== Create Python 3.8 environment ==="
echo "Location: ${prefix}"
conda create --prefix ${prefix} python=3.8

echo -e "\n=== Activate ${prefix} ==="
conda activate ${prefix}

echo -e "\n=== Installing coffea ==="
conda install -c conda-forge coffea
echo -e "\n=== Installing xrootd ==="
conda install -c conda-forge xrootd
echo -e "\n=== Installing awkward ==="  # Should already be installed with coffea
conda install -c conda-forge awkward
echo -e "\n=== Installing uproot ==="  # Should already be installed with coffea
conda install -c conda-forge uproot
echo -e "\n=== Installing uproot3 ==="  # Should already be installed with coffea
conda install -c conda-forge uproot3
echo -e "\n=== Installing pandas ==="
conda install -c anaconda pandas
echo -e "\n=== Installing matplotlib ==="
conda install -c conda-forge matplotlib
echo -e "\n=== Installing seaborn ==="
conda install -c anaconda seaborn
echo -e "\n=== Installing energyflow ==="
pip install energyflow
echo -e "\n=== Installing ROOT ==="
conda install -c conda-forge root
```
Important: on `lxplus` `conda` may complain a bit about non-existing or unaccessible directories - patiently create these directories and change permissions as advised by `conda`. It should work.

### Use virtual environment
Activate your virtual environment:
```
conda activate svj
```

It is also possible to do:
```
source ${PWD}/svj/bin/activate
```

At the end, you can deactivate the virtual env:
```
deactivate
```