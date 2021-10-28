### Usage
```
usage: convertToSuperPFNano.py [-h] -i INPUTFILES -o OUTPUT [-c CHUNK_SIZE] [-m MAX_CHUNKS] [-n N_WORKERS]
                               [-debug]

optional arguments:
  -h, --help            show this help message and exit
  -i INPUTFILES, --inputFiles INPUTFILES
                        Format: Comma separated list of files or txt file with
                        list of file (1 file name per line)
  -o OUTPUT, --output OUTPUT
                        Output ROOT file
  -c CHUNK_SIZE, --chunk_size CHUNK_SIZE
                        Size of the data chunks (default=100000)
  -m MAX_CHUNKS, --max_chunks MAX_CHUNKS
                        Maximum number of chunks to process, no flag means no maximum
  -n N_WORKERS, --n_workers N_WORKERS
                        Number of worker nodes (default=4)
  -debug, --debug       Debug mode
```