Code in directory: `PFNanoAODExtensionProducer`

This code adds a few information needed before proceeding with pre-selection, addition of new branches and further analysis:
* cross-section in `Metadata/GenCrossSection`
* initial cut flow table `CutFlow` with branches `Initial` and `Final`
* if the original file was a PFNanoAOD, `Metadata/OriginalFormat`

### Usage
Latest usage from `python makePFNanoAODExtension.py -h`.
```
usage: makePFNanoAODExtension.py [-h] -i INPUT_FILE_NAME -o OUTPUT_FILE_NAME [-c CHUNK_SIZE] [-m MAX_CHUNKS]
                                 [-n N_WORKERS] [--skip_bad_files]
                                 [-e {iterative,futures,dask/condor,dask/slurm}]
                                 [-voms VOMS] -xsec GEN_CROSS_SECTION [-debug]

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
  --skip_bad_files      Skip bad files
  -e {iterative,futures,dask/condor,dask/slurm}, --executor_name {iterative,futures,dask/condor,dask/slurm}
                        The type of executor to use (default=futures)
  -voms VOMS, --voms VOMS
                        Path to voms proxy, accessible to worker nodes
  -xsec GEN_CROSS_SECTION, --gen_cross_section GEN_CROSS_SECTION
                        Sample cross section before pre-selection, mandatory argument
  -debug, --debug       Debug mode
```