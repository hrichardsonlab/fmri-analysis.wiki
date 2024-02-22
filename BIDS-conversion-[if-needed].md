DICOM data need to be converted to BIDS format for any projects with ongoing data collection. For the EBC data, this is done using the [bids_conversion.sh](https://github.com/hrichardsonlab/fmri-analysis/blob/master/scripts/01.bids/bids_conversion.sh) script. Variations of this script are available for converting the [healthy volunteer (HV)](https://github.com/hrichardsonlab/fmri-analysis/blob/master/scripts/01.bids/bids_conversion-HV.sh) and [pilot data](https://github.com/hrichardsonlab/fmri-analysis/blob/master/scripts/01.bids/bids_conversion-pilot.sh) to BIDS format. 

This script does the following:
* creates the BIDS directory in the _/EBC/preprocessedData/_ folder
* checks that the functional runs are of the expected length (i.e., have the correct number of dicoms). If a functional run does not have the correct number of dicoms, the run is excluded from BIDS conversion
* uses dcm2bids within a conda environment for the DICOM to BIDS conversion. The dcm2bids executable is saved in the _/EBC/processing/tools/dcm2bids_ folder.
* uses dwiextract within MRtrix to properly convert the DWI data. This is located in _/EBC/local/MRtrix3_stable/mrtrix3/bin/dwiextrac_
* uses a configuration file (e.g., [TEBC-5Y_config_file.json](https://github.com/hrichardsonlab/fmri-analysis/blob/master/data/config_files/TEBC-5Y_config_file.json)) to use match the sequence names (specified in the folder names in the raw data) with the BIDS formatted naming convention.
  * This configuration file will need to be modified for any non-TEBC data.
  * One important component of the configuration file is the "IntendedFor" field under the fieldmap data. This field must point to the functional data in order for fMRIPrep to correctly implement field map distortion correction. The field uses numerical references with 0 refering to the first scan specified in the config file, 1 to the second scan, and so on. Currently, the functional data correspond to scans 12, 13, and 14 which is why these numbers are specified here. Changing the order of the scan data in the config file will require updating these numbers.
  * You can confirm that the configuration file correctly linked the field map and functional data by opening one of the json files in the fmap folder (*magnitude1.json, magnitude2.json, phasediff.json). The bottom of the json file should have the IntendedFor field with the functional data listed like this:
![fieldmap_json](https://github.com/hrichardsonlab/fmri-analysis/assets/32525479/07fbc367-18aa-4430-a952-ee28c86832f9)

The BIDS conversion script can be run in your project directory. It requires that a text file containing the names of the raw data folders to convert is passed in the script call:

`./bids_conversion.sh list.txt`
