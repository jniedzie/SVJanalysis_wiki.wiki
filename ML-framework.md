The ML framework allows to train different NN architectures, evaluate them and plot performance plots. The code is located in "MLFramework" directory. Before running any code in this directory, you'll need to create a conda environment with python 3 and install several modules. Refer to instructions in [Creating SVJ virtual environment](https://github.com/jniedzie/SVJanalysis_wiki/wiki/Creating-SVJ-virtual-environment).

### Preparing input data

Before any training can be done, you need to prepare the input data. Depending on your use case, you may find some tips on that in one or more of the following sections:
* [PFNanoAOD production from CMSSW MiniAOD](https://github.com/jniedzie/SVJanalysis_wiki/wiki/PFNanoAOD-production-from-CMSSW-MiniAOD)
* [Conversion to PFNanoAOD](https://github.com/jniedzie/SVJanalysis_wiki/wiki/Conversion-to-PFNanoAOD)
* [Extending PFNanoAOD with minimal information](https://github.com/jniedzie/SVJanalysis_wiki/wiki/Extending-PFNanoAOD-with-minimal-information)
* [Producing branches](https://github.com/jniedzie/SVJanalysis_wiki/wiki/Producing-branches)
* [Merging NTuples](https://github.com/jniedzie/SVJanalysis_wiki/wiki/Merging-NTuples)

### Preparing config file

Next step is to prepare the config file - instructions on how to do that: [Preparing config file](https://github.com/jniedzie/SVJanalysis_wiki/wiki/Preparing-config-file)

### Training

Training is done in `train.py` script. You should run it providing path to the config, for instance:

```bash
python train.py -c config/ae_default.py
```

### Producing evaluation objects

After the training is done, you'll need to produce files containing areas under ROC curves, AUCs, training metrics evolution etc. You can use `prepareEvaluationObjects.py` - you can select at the top of this script which objects you want to store (usually it's a good idea to start with `do_rocs = True` and other ones set to `False`). Then you can run the script providing path to the config (same as during the training):

```bash
python prepareEvaluationObjects.py -c configs/ae_default.py
```

### Plotting and analyzing results

In the ML framework directory, in analysis subdirectory, you will find a few scripts that can visualize training results using the ROOT file created by `prepareEvaluationObjects.py`. They either take the same config path as an argument as before, or you need to specify paths to the ROOT file with evaluation objects at the top of the script. Here some examples of commands that may be useful:

```bash
# Produces a table with AUC's for different signals
python drawAUCtable.py -c configs/ae_default.py

# Draws ROC curves for - point to files with evaluation objects and specify signals to plot
python compareRocs.py
```

### Adding new architecture to the framework

In case you want to extend the ML framework adding a new architecture, follow instructions here:
* [Implementing new Trainer class](https://github.com/jniedzie/SVJanalysis_wiki/wiki/Creating-new-Trainer-class)
* Implementing new Evaluator class (documentation missing)
