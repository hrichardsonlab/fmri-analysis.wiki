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