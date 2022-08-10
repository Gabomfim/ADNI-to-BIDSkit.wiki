Downloaded ADNI's MRI data follows a specific organisation, which we will call _ADNI-MRI file structure_. To use BIDS tools, such as fMRI and other pre-processing tools, this data needs to be converted to the BIDS standard. This report explains the several steps needed to perform this task.

# Converting ADNI file structure to BIDSkit input file structure

To convert data in the ADNI file structure to the BIDS file structure in order to use BIDS tools, _bidskit_ is used. But in order to use _bidskit_, data must be inputted in a specific format, as specified in [bidskit's documentation](https://github.com/jmtyszka/bidskit).

For that purpose, the [adni_to_bidskit.py](https://github.com/Gabomfim/ADNI-to-BIDSkit/blob/main/adni_to_bidskit.py) script was created. The script receives the root folder of a dataset following the ADNI file structure and outputs a new _bidskit_ compliant dataset organized inside a `sourcename` directory.

To use the script, clone the repository and execute the code below:

`$ python3 adni_to_bidskit.py -d <path-to-the-ADNI-dataset-downloaded>`

Here, the argument `-d` receives the _ADNI-MRI file structure_ compliant dataset root path.
The output is a `sourcename` directory, which can be used as input for _bidskit_ to perform the conversion to the BIDS standard.

# _bidskit_ installation, configuration and usage

In order to easily install and configure _bidskit_, Docker is used. [Install Docker by following the original documentation](https://docs.docker.com/engine/install/).

A Docker image is made available by the _bidskit_ creator. Executing the code below installs the latest image with _bidskit_ ready for use.

`$ docker pull jmtyszka/bidskit`

