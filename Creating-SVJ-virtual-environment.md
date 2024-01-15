This page explains how to create a virtual environment to run the framework, including using the Machine Learning Framework.    
**Important note:** If you are a semester project student, you should skip this part and source Florian's virtual env. See instructions at the bottom of the [Setup](Setup) page.

### Install Micromamba
Follow the instructions [here](https://github.com/conda-forge/miniforge#install) to install micromamba.     
At PSI T3, because your home has limited storage, you should install `conda` in `/work/<username>/miniforge3`.    
Usage is just like `conda` but instead type `micromamba`.

### Install `conda` **[DEPRECATED]**
We recommend creating a virtual environment with Coffea run Coffea-based code in this repository. `conda` is already installed on `lxplus` machines, but this is not the case at `t3ui01.psi.ch`         
If you need to install `conda`, go to https://conda.io/projects/conda/en/latest/user-guide/install/linux.html#installing-on-linux and follow instructions there.     
At PSI T3, because your home has limited storage, you should install `conda` in `/work/<username>/anaconda3`.

### Create virtual environment
You can run the following commands or write them to `makeSVJEnv.sh` and `source makeSVJEnv.sh`.
```bash
name=svj

echo -e "\n=== Create Python 3.8 environment with name ${name} ==="
conda create --name ${name} python=3.8

echo -e "\n=== Activate ${name} ==="
conda activate ${name}

# For I/O and array manipulations
echo -e "\n=== Installing xrootd ==="
conda install -c conda-forge xrootd
echo -e "\n=== Installing coffea ==="
conda install -c conda-forge coffea">=0.7.8"

# For plotting
echo -e "\n=== Installing matplotlib ==="
conda install -c conda-forge matplotlib
echo -e "\n=== Installing mplhep ==="
pip install mplhep
echo -e "\n=== Installing seaborn ==="
conda install -c anaconda seaborn

# For job submission
echo -e "\n=== Installing dask-jobqueue ==="
conda install dask-jobqueue -c conda-forge

# For the ML framework
echo -e "\n=== Installing scikit-learn ==="
conda install -c anaconda scikit-learn
echo -e "\n=== Installing pandas ==="
conda install -c anaconda pandas
echo -e "\n=== Installing tensorflow ==="
echo "Check tensorflow version! Tenserflow 2 needed!"
conda install -c conda-forge tensorflow
echo -e "\n=== Installing keras ==="
conda install -c conda-forge keras
echo -e "\n=== Installing braceexpand ==="
conda install -c conda-forge braceexpand
echo -e "\n=== Installing scikit-learn ==="
conda install -c intel "scikit-learn>=0.24"

# For EFP
echo -e "\n=== Installing energyflow ==="
pip install energyflow
echo -e "\n=== Installing POT ==="
conda install -c conda-forge "pot==0.7.0"

# Also install ROOT for plotting
echo -e "\n=== Installing ROOT ==="
conda install -c conda-forge root

# For easier calculations with vectors
echo -e "\n=== Installing vector ==="
conda install -c conda-forge vector 

# Install ssh-access library paramiko
conda install paramiko

# Install DataFrame Image package
pip install dataframe_image

# Install CUDA and TF-GPU (needed for training on GPUs)
conda install cudatoolkit
conda install cudnn
conda install tensorflow-gpu

# Auxiliary package for plotting with keras
conda install pydot


# Install shap for model explanation
conda install -c conda-forge shap

# To make gif
conda install -c conda-forge imageio


# Install PyTorch
echo -e "\n=== Installing PyTorch ==="
# Need to use this specific command line because GPU node at T3 have CUDA 10.0
pip install torch==1.4.0 -f https://download.pytorch.org/whl/cu100/torch_stable.html
pip install torchmetrics

# To visualize PyTorch architectures
conda install -c conda-forge torchview

pip install pytest

# Installing modified version of the MDMM
pip install mdmm && cd $(python -m site | grep "site-packages'," | cut -d"'" -f2)/mdmm && git clone git@github.com:fleble/mdmm.git && cp mdmm/mdmm/mdmm.py . && rm -rf mdmm


# To visualize ML trainings
pip install comet_ml
```
Important: on `lxplus` `conda` may complain a bit about non-existing or unaccessible directories - patiently create these directories and change permissions as advised by `conda`. It should work.

Important (if installing on your machine): if you have a local `ROOT` installation, there could be a clash with the `conda` environment. To avoid this, make sure you haven't sourced `thisroot.sh` from the local `ROOT` installation when creating the env (i.e., check your .bashrc or equivalent)

### Tips on lxplus
You can install the virtual env in your `eos` home directory, which has more space than your lxplus home.    
It may be that installing the virtual env takes forever on lxplus. If so, install your virtual env on the PSI T3, pack it, move it to lxplus with `scp` and unpack it in your eos/lxplus home. Instructions on how to pack/unpack the venv can be found [here](https://www.anaconda.com/blog/moving-conda-environments).


### Use virtual environment
Activate your virtual environment:
```
conda activate svj
```

It is also possible to do:
```
source <path_to_the_env>/svj/bin/activate
```

At the end, you can deactivate the virtual env:
```
deactivate
```