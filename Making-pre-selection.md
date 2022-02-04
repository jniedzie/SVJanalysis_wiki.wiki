### Overview
Code in directory [preSelection](https://github.com/eth-svj/SVJanalysis/tree/main/preSelection)

The pre-selections to apply must be defined in a script having a function called `process`. The `-p` flag should point to this script (without the `.py` extension).   
An example can be found [here](https://github.com/eth-svj/SVJanalysis/blob/main/preSelection/tChannelPreSelection.py).    
The pre-selection can be easily performed by using high-level syntax:
```python
events.filter_collection("Jet", (events.Jet_pt > 30) & (abs(events.Jet_eta) < 2.4) & (events.Jet_jetId == 6))
events.filter(events.nJet >= 2, inplace=True)
```

The cut flow information can be easily updated using high-level syntax:
```python
update_cut_flow(accumulator, "2GoodAk4Jets", events)
```

### Usage
```
usage: makePreSelection.py [-h] -i INPUT_FILE_NAME -o OUTPUT_FILE_NAME [-c CHUNK_SIZE]
                           [-m MAX_CHUNKS] [-n N_WORKERS] -p PROCESS_MODULE_NAME [-debug]

optional arguments:
  -h, --help            show this help message and exit
  -i INPUT_FILE_NAME, --input_file_name INPUT_FILE_NAME
                        Input ROOT file name
  -o OUTPUT_FILE_NAME, --output_file_name OUTPUT_FILE_NAME
                        Output ROOT file name
  -c CHUNK_SIZE, --chunk_size CHUNK_SIZE
                        Size of the data chunks (default=100000)
  -m MAX_CHUNKS, --max_chunks MAX_CHUNKS
                        Maximum number of chunks to process, no flag means no maximum
  -n N_WORKERS, --n_workers N_WORKERS
                        Number of worker nodes (default=4)
  -p PROCESS_MODULE_NAME, --process_module_name PROCESS_MODULE_NAME
                        Script with a process function defining the coffea process (without
                        .py)
  -debug, --debug       Debug mode
```

### Output
The output skimmed ROOT files have the same trees as the input ROOT files with the following updates:
* `Events`: contains now only events passing event-level cuts and objects passing object-level cuts
* `CutFlow`: number of events (sum of generator weights) after each cut are added to the tree
* `MetaData`: TTree with the following branches
  * `GenCrossSection`: cross-section in pb (before any selection)
  * `OriginalFormat`: a code to know the original format of the file if need be (not used in the FW at the moment)