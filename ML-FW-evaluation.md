After the training is done, you'll need to produce files containing areas under ROC curves, AUCs, training metrics evolution etc. You can use `prepareEvaluationObjects.py` - you can select at the top of this script which objects you want to store (usually it's a good idea to start with `do_rocs = True` and other ones set to `False`). Then you can run the script providing path to the config (same as during the training):

```bash
python prepareEvaluationObjects.py -c configs/ae_default.py
```