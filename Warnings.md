### Running in parallel
Coffea should not be used in parallel for making new branches. It can be safely used in the conversion to PFNanoAOD and pre-selection.   
When running coffea in parallel, the different chunks can be added in a different order (depending on the speed of the different cores).    
When sending jobs or running locally to make new branches, always use `-e iterative`.    