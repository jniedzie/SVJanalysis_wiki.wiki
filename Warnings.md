### Running in parallel
Coffea should not be used in parallel after conversion to PFNanoAOD.    
When running coffea in parallel, the different chunks can be added in a different order (depending on the speed of the different cores).    
When sending jobs or running locally to make pre-selection and new branches, always use `-e iterative`.    