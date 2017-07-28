The CL_preprocess.py utility guides the user through a multi-step process for pre-processing satellite and associated model data. The user is guided to
1. Download satellite data
2. Prepare input for the AMF calculator and execute it
3. Apply the pacific correction
4. Calculate vertical columns
5. Filter out poor-quality data

The utility creates new files at each stage of the process. When setting up a new run of the pre-processor, a set of directories are created to contain these.

## Run management ##
Before a new run can be processed, some directories and links need to be created.

* The `D` option allows the user to select the top-level directory - the pre-processor will read and write data to sub-directories of this folder.

* The `N` option prompts the user to create a new (empty) set of directories and new links in preparation for a new run.
The user will then be asked to specify the following things:
    1. The name of the run. This will be the name of the subdirectory of the top-level directory within which all the run's files will be saved.
    2. The span of dates the user wishes to process data for.
    3. The location of the satellite data on the user's file system. A symbolic link is created. The user here should write the full path of a folder that contains all the satellite data files to be read. It is OK if the user here specifies an empty directory and later adds the data to this.
    4. The directory containing the GEOS-Chem output. This output will be associated with the satellite data and used to calculate the AMF. A symbolic link will be created.

* The `R` option allows the user to switch to a different run in the current top-level directory.