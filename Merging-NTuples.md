### Overview
Code in directory [nTuplesMerger](https://github.com/eth-svj/SVJanalysis/tree/main/nTuplesMerger)

Allowed merging strategies (`-m`/`--mergingAlgo` flag) are:
* `events`: appends together trees with different events but same branches (the number of events in the tree changes, but not the number of branches)
* `branches`: appends together trees with different branches but same trees (the number of branches in the tree changes, but not the number of events)
* `sum`: sums together the branches (the number of branches and their size does not change)
* `firstFound`: takes the first found tree from the input files list (ordered as it is after the `-i` flag)

### Usage
Latest usage using `python mergeNTuples.py -h`.

```
usage: mergeNTuples.py [-h] -i INPUTFILES -t TREES -m MERGINGALGO -o OUTPUTFILE [-debug]

optional arguments:
  -h, --help            show this help message and exit
  -i INPUTFILES, --inputfiles INPUTFILES
                        Input ROOT file used to make new branches
  -t TREES, --trees TREES
                        Trees to merge
  -m MERGINGALGO, --mergingAlgo MERGINGALGO
                        Merging algorithm. Choices=['branches', 'events', 'sum','firstFound']
  -o OUTPUTFILE, --outputfile OUTPUTFILE
                        Output ROOT file name
  -debug, --debug       Debug mode
```

### Example
```bash
python mergeNTuples.py --i ${input_file_1},${input_file_2} --trees Events,CutFlow,Metadata,LuminosityBlocks,Runs --mergingAlgo branches,firstFound,firstFound,firstFound,firstFound -o ${output_file}
```