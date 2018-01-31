1. Download the repository to the folder of choice. (see [here](https://git-scm.com/docs/git-clone) for documentation on `````git-clone`````)

or
2. Using the `chmod` command, make the following files executable:

    `````chmod +x CL.py`````

    `````chmod +x CL_preprocess.py`````

    `````chmod +x pacific_offline.py`````

3. sat_pp requires the following python modules. `````pip install````` those not present on your system. (In practical terms, it is easiest to try to execute `````./CL.py````` and see which modules aren't present on startup).
    * `````os`````
    * `````sys`````
    * `````datetime`````
    * `````copy`````
    * `````cPickle`````
    * `````brewer2mpl`````
    * `````matplotlib`````
    * `````numpy`````
    * `````math`````
    * `````geopy`````
    * `````scipy`````
    * `````numbers`````
    * `````bpch`````
        * This module is deprecated, and replacing it within the code is an open task. On the Edinburgh system, the bpch module code required a small bug fix adjustment, changing line 701 in `````bpch.py````` to be `````datamap = memmap(bpch_path, dtype = time_type, offset = _general_header_type.itemsize, mode = mode, shape = (int(itemcount,)))`````
    * `````dateutil`````

4. Install the [amf581g](https://github.com/LukeSurl/amf581g) utility in a separate folder.

