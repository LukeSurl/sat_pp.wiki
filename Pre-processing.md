The CL_preprocess.py utility guides the user through a multi-step process for pre-processing satellite and associated model data. The user is guided to
1. Download satellite data
2. Prepare input for the AMF calculator and execute it
3. Apply the pacific correction
4. Calculate vertical columns
5. Filter out poor-quality data

The utility creates new files at each stage of the process. When setting up a new run of the pre-processor, a set of directories are created to contain these.

## Run management ##
Before a new run can be processed, some directories and links need to be created.

The [D] option allows the user to select the top-level directory - the pre-processor will read and write data to sub-directories of this folder.

The [N] option prompts the user to create a new (empty) set of directories and new links in preparation for a new run.


The [R] option allows the user to select a 