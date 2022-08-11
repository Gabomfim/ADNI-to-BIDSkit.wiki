Downloaded ADNI's MRI data follows a specific organisation, which we will call _ADNI-MRI file structure_. To use BIDS tools, such as fMRI and other pre-processing tools, this data needs to be converted to the BIDS standard. This report explains the several steps needed to perform this task.

## Converting _ADNI-MRI file structure_ to _bidskit_'s input file structure

To convert data in the ADNI file structure to the BIDS file structure, _bidskit_ is used. But in order to use _bidskit_, data must be inputted in a specific format, as specified in [_bidskit_'s documentation](https://github.com/jmtyszka/bidskit/blob/master/docs/QuickStart.md).

For that purpose, the [adni_to_bidskit.py](https://github.com/Gabomfim/ADNI-to-BIDSkit/blob/main/adni_to_bidskit.py) script was created. The script receives the root folder of a dataset following the _ADNI-MRI file structure_ and outputs a new _bidskit_ compliant dataset organized inside a `sourcename` directory.

To use the script, clone the repository and execute the code below:

`$ python3 adni_to_bidskit.py -d <path-to-the-ADNI-dataset-downloaded>`

Here, the argument `-d` receives the _ADNI-MRI file structure_ dataset root path.
The output is a `sourcename` directory, which can be used as input for _bidskit_ to perform the conversion to the BIDS standard.

## _bidskit_ installation

In order to easily install and configure _bidskit_, Docker is used. [Install Docker by following the original documentation](https://docs.docker.com/engine/install/).

A Docker image is made available by the _bidskit_ creator. Executing the code below installs the latest image with _bidskit_ ready for use.

`$ docker pull jmtyszka/bidskit`

## _bidskit_ usage

To use _bidskit_ to convert the data in outputted by the `adni_to_bidskit.py` script to the BIDS standard, move the `sourcename` directory generated to an empty folder, which we will call `wrapper-dir`, and execute the command below from it:

`$ docker run -it -v [full-path-to-wrapper-dir]:/dataset jmtyszka/bidskit bidskit -d /dataset`

Please, be sure to use the full path to `wrapper-dir`, instead of the relative path. Do not rename the `sourcename` directory, as it is a _bidskit_ requirement.

This command should generate several files inside the folder. These files hold instructions to name files and directories, and to generate BIDS sidecar files containing metadata for the dataset. You can follow the [ _bidskit_ instructions](https://github.com/jmtyszka/bidskit/blob/master/docs/QuickStart.md) to edit these files properly.

**This step is optional**, as _bidskit_ already sets placeholders for required values. To understand metadata required by the BIDS standard, access the [BIDS starter kit](https://bids-standard.github.io/bids-starter-kit/folders_and_files/metadata.html).

Once done, execute again the following command:

`$ docker run -it -v [full-path-to-wrapper-dir]:/dataset jmtyszka/bidskit bidskit -d /dataset`

The conversion may take a while. This time, once the execution finishes, `wrapper-dir` will be a BIDS compliant dataset. Notice that BIDS validator is used to verify if `wrapper-dir` indeed follows the BIDS standard. If the data produced is not compatible with BIDS, review the steps above.