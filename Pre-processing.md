The CL_preprocess.py utility guides the user through a multi-step process for pre-processing satellite and associated model data. The user is guided to
1. Download satellite data
2. Extract this data into a processable form
3. Execute the AMF calculator
4. Apply the pacific correction
5. Calculate vertical columns
6. Filter out poor-quality data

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
The 

* The `R` option allows the user to switch to a different run in the current top-level directory.

## Downloading data ##
If option `[1] Download new 'main' satellite data` is selected, the user will be presented with instructions on how to download the satellite data (directing the user to http://mirador.gsfc.nasa.gov/). The pre-processor is not capable of downloading the data itself.

## Data extraction ##
Option `[3] Extract data from main satellite files and generate input for AMF calculator` will read all of the satellite data within the specified folder for the specified date range. For each date in this range, a `.p` file will be created in the `p1` sub-directory, and a `.csv` file will be created in `amf_input`. Data points with negative solar zenith angles are removed at this point, as these cause crashes in the AMF calculator.

At the end of this (possibly quite lengthy) process, the user will be prompted for the directory of the amf calculator. The pre-processor will create a shell script which is executed in the next stage of the process.

Option `[3b]` does only the shell script creation.

## AMF calculation ##
The AMF calculator takes a significant length of time to process each day's data. Therefore, the pre-processor prepares a script to submit multiple jobs to an LSF queue, allowing the data to be processed in parallel.

Option `[4] Run AMF calculator` executes the shell script created. The AMF calculator is run as an external program, so there is no prompt as to when it completes in the pre-processor.

## Apply pacific correction ##
_Note: This step can be run while waiting for the AMF calculation to finish._

Option `[5] Apply pacific correction to slant columns` reads the file created by the [[offline pacific correction]]. The user is prompted for the path to this file. 
