### Running in parallel
When running coffea in parallel, the different chunks can be added in a different order (depending on the speed of the different cores).    
So **coffea should not be used in parallel for making new branches**.    
When sending jobs or running locally to make new branches, always use `-e iterative`.    
It can be safely used in the conversion to PFNanoAOD and pre-selection. But keep in mind that the events might be ordered differently than in the input file.    
