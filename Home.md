Welcome to the Wiki for the Richardson Lab fMRI Analysis Pipeline!

_Note that the scripts were initially developed to run on the EBC server using the TEBC-5y cohort data. At the moment, adapting the scripts for local use or use on other datasets will require updating the directories specified in each script._

# Setting up a project
Projects should be set up in your own folder (i.e., not in a shared/public folder). On the EBC server, this will be your _/EBC/home/UUN_ folder. **Do not set up a project in your _/home/UUN_ folder because there is limited space in the _/home_ directory.** Most of the scripts will terminate if run from outside the _/EBC_ directory.

To get started, copy the [_setup_project.sh_](https://github.com/hrichardsonlab/fmri-analysis/blob/master/scripts/00.setup/setup_project.sh) script to the folder where you want to set up the project:

`cp setup_project.sh /EBC/home/UUN`

This script will create a structured project folder and copy the relevant script and data files from a shared location on the EBC server (_/EBC/processing/_). Run the script in the folder where you want to setup the project and specify a project name (**with no spaces in the name!**) in the script call:

`./setup_project.sh PROJECT_NAME`

The final step to setting up your project is to create symbolic links to the singularity images on the server to avoid creating copies each time someone sets up a project. To do this, run the [symlink_singularities.sh](https://github.com/hrichardsonlab/fmri-analysis/blob/master/scripts/00.setup/symlink_singularities.sh) script in your project scripts folder:

`./scripts/00.setup/symlink_singularities.sh`

You should now have the following project structure:
![project_structure](https://github.com/hrichardsonlab/fmri-analysis/assets/32525479/655fbc9e-661e-4d77-98a6-cb7228ea6298)

Subsequent analysis steps should be run from within the scripts directory in this project folder.

# BIDS conversion [if needed]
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
![fieldmap_json](https://github.com/hrichardsonlab/fmri-analysis/assets/32525479/37275e0e-9934-4760-a73a-578bfd7e12dd)

The BIDS conversion script can be run in your project directory. It requires that a text file containing the names of the raw data folders to convert is passed in the script call:

`./bids_conversion.sh list.txt`

# MRIQC [if needed]


# Preprocessing

# Visual data inspection
Visually inspect the outputs of fmriprep to ensure that preprocessing worked well and the data look as expected. Generally there should not be issues at this step, but it is good practice to confirm. In the old days, preprocessing steps sometimes failed/behaved weirdly, especially with lower quality / higher motion data (e.g., coregistration could fail such that images across runs were not aligned correctly, or masks could exhibit "holes"). 

Visual inspection steps are:
1. Check coregistrations. Are the normalised functional images from one run aligned with those from other runs (i.e., a given coordinate refers to the same place)? Are the normalised functional images correctly aligned with the MNI template? Check the match of the cortical envelope and internal features like the AC–PC and major sulci.

2. Check masks. Does the mask include all voxels in the brain? If there is a sharp, linear cut-off, this reflects cut-off due to the slice prescription at the scanner (i.e., the bounding box did not include all of the brain).

HR: Melissa: I'm actually not sure what the mask situation is w/ the new pipeline / how it is used. i.e., maybe there's a specific grey matter mask rather than a whole brain mask? If it seems like this is not a useful step for this pipeline, it's okay to omit it. 

3. Anything else generated by fMRI prep that would be useful to consider prior to further motion exclusions / 1st level modeling? 

# Motion 

# First-level modeling


