In the ML framework directory, in analysis subdirectory, you will find a few scripts that can visualize training results using the ROOT file created by `prepareEvaluationObjects.py`. They either take the same config path as an argument as before, or you need to specify paths to the ROOT file with evaluation objects at the top of the script. Here some examples of commands that may be useful:

```bash
# Produces a table with AUC's for different signals
python drawAUCtable.py -c configs/ae_default.py

# Draws ROC curves for - point to files with evaluation objects and specify signals to plot
python compareRocs.py
```