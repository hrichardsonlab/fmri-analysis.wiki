If you are off campus, you will need to VPN into the campus network (eduroam) in order to log on to any of the university servers. Information on how to set-up a VPN using FortiClient is provided [here](https://www.ed.ac.uk/information-services/computing/desktop-personal/vpn/forticlient-vpn). You may need to initially register to use the university VPN (more information on [this page](https://www.ed.ac.uk/information-services/computing/desktop-personal/vpn/vpn-service-registration)).

# Logging onto the HERS server
Log in through the terminal: 
`ssh -X username@ppls-uus-hr.ppls.ed.ac.uk` 

Then enter your UUN password.

See below for instructions on how to use MobaXterm (for Windows users) and WindTerm (for Mac users).

# Logging onto the EBC server
The easiest way to access and use the server is via [MobaXterm](https://mobaxterm.mobatek.net/download.html) (for Windows users), or [WindTerm](https://github.com/kingToolbox/WindTerm)) (for Mac Users).

The EBC server must be accessed from a wired connection within the university for security. This means you will not be able to access the server directly via your laptop. To circumvent this and allow for server access from wireless devices, we log onto the server in two stages:

(1) **Connect to a wired desktop.** This could be any wired desktop, but historically we access a computer in CCBS that was initially set up for Manuel to access the server. Open MobaXterm (or a terminal window) and type the following command to connect to Manuel-the-server:

`ssh -X manuel@mvm-qmri-0315.med.ed.ac.uk`

You will be prompted to enter a password. Please contact Melissa for the password. Once you have successfully logged on, you can now log onto the server.

(2) **Connect to the server from the wired desktop.** From within the MobaXterm/terminal window connected to Manuel-the-server, type the following command:

`ssh -X -p22322 <UUN>@129.215.66.24`

The server is synced with your university credentials so you can use your UUN password when prompted.

If you are using MobaXterm, you can save these details in your session settings to make it easier to access the server. The screenshot below shows how to configure the settings (using your username in place of mine).

![mobxterm_setup](https://github.com/hrichardsonlab/fmri-analysis/assets/32525479/edffc95c-e816-48b6-8448-8332122b3459)

For Mac users WindTerm is an alternative to MobaXterm, once downloaded (from the [WindTerm github](https://github.com/kingToolbox/WindTerm)) you can save the session by:
1) Clicking Session -> New Session in the top left corner
2) in the SSH tab under "Session" insert the details for access to manuel the computer
3) under "X11" turn on X11 forwarding and then click connect
4) repeat 1.
5) in the SSH tab under "Session" insert details for accessing the EBC server, replacing {user} with your username and updating the port number
6) under "Proxy" select Proxy Type "Jump servers" and then for Jump Server 1 the previously saved session for manuel the computer
7) repeat 3.
8) You can find your saved sessions in the right hand top corner and connect to the EBC server by double clicking the EBC session

![WindTerm_setup](https://github.com/user-attachments/assets/dc119439-4ddc-40ce-9999-1b2f21863be0)

# Logging onto Ebby
There are two ways to log into Ebby:

(1) Logging in through the terminal: 
To log into Ebby through the terminal, open terminal and type: 
`ssh -X username@ebby.ppls.ed.ac.uk` 
Then enter your password. 

(2) Logging in with X2Go:
X2Go is a way to interact w/ Ebby as if it were a personal machine (i.e., a virtual desktop). If you haven't downloaded X2Go, it's available [here](https://wiki.x2go.org/doku.php/download:start). 

# Build singularity images
**Note that a singularity only needs to be built on a server once, so this step has very likely already been completed.**

The singularity images must be built before setting up your project folder. If they are not, then your project singularity images folder will not have symbolic links to the shared singularity images, and you will not be able to run scripts.

The first time a user calls a singularity image, the singularity will be built into a sandbox folder in their _project/singularity_images_ folder. This can take several minutes. After this initial set-up, the scripts will refer to this pre-built sandbox folder.

### dcm2bids

On the HERS server, BIDS conversion is done using a singularity that contains the necessary tools to convert raw dicom images to BIDS format, most notably dcm2bids. The dcm2bids singularity was built in the _/RichardsonLab/processing/singularity_images/_ directory using the following code: 

`APPTAINER_TMPDIR=/RichardsonLab/processing APPTAINER_CACHEDIR=/RichardsonLab/processing sudo apptainer pull /RichardsonLab/processing/singularity_images/dcm2bids.simg docker://unfmontreal/dcm2bids:3.2.0`

### MRIQC

On the HERS server, the MRIQC singularity was built in the _/RichardsonLab/processing/singularity_images/_ directory using the following code: 

`APPTAINER_TMPDIR=/RichardsonLab/processing APPTAINER_CACHEDIR=/RichardsonLab/processing singularity build /RichardsonLab/processing/singularity_images/mriqc-24.0.0.simg docker://nipreps/mriqc:24.0.0`

On EBC and Ebby, a similar command was used.

### fMRIPrep

On the HERS server, the fMRIPrep singularity was built in the _/RichardsonLab/processing/singularity_images/_ directory using the following code: 

`APPTAINER_TMPDIR=/RichardsonLab/processing APPTAINER_CACHEDIR=/RichardsonLab/processing singularity build /RichardsonLab/processing/singularity_images/fmriprep-24.0.0.simg docker://nipreps/fmriprep:24.0.0`

On EBC and Ebby, a similar command was used.

### nipype

On the HERS server, the nipype singularity was built in the _/RichardsonLab/processing/singularity_images/_ directory using the following code: 

`APPTAINER_TMPDIR=/RichardsonLab/processing APPTAINER_CACHEDIR=/RichardsonLab/processing singularity build /RichardsonLab/processing/singularity_images/nipype.simg docker://nipype/nipype:latest`

On EBC and Ebby, a similar command was used.

#### update nilearn

The version of nilearn in the nipype singularity is 0.9.2, but we need version 0.10.3 to run the _timecourse_pipeline_* (described in greater detail [here](https://github.com/hrichardsonlab/fmri-analysis/wiki/7.-First%E2%80%90level-modeling)). Updating nilearn requires modifying and rebuilding the singularity image. To do this, you must have sudo privledges on the server you're building the singularity on because singularities are read-only by default.

1. build sandbox directory: `sudo singularity build --sandbox /RichardsonLab/processing/singularity_images/nipype_sandbox nipype.simg`
2. make the sandbox editable and enter: `sudo singularity shell --writable nipype_sandbox`
3. install latest version of nilearn from within python in the singularity: `/neurodocker/startup.sh python -m pip install nilearn==0.10.4`
4. exit python `exit()` and the singularity `exit`
5. build the edited sandbox directory into a new singularity image called _nipype_nilearn.simg_: 
`sudo singularity build /RichardsonLab/processing/singularity_images/nipype_nilearn.simg nipype_sandbox`

_* for those interested in why: a fix was made to the clean_img function (which is used for processing timecourses) to allow using a kwargs 'clean__sample_mask' argument to correctly reshape the nifti image to the dimensions of the denoised output. This is critical after scrubbing (i.e., dropping high motion volumes from the data) because the data are output with fewer volumes. The argument is passed to the signal.clean function. Prior to this fix, there was no way of using clean_img to scrub data because the function does not take sample_mask as an argument._

#### update tedana

We use tedana to process multi-echo data acquired in the lab, but it is not installed in the singularity we use. This does not apply to EBC data (i.e., this step can be skipped on the EBC server). Just as with nilearn, installing tedana requires modifying and rebuilding the singularity image. To do this, you must have sudo privledges on the server you're building the singularity on because singularities are read-only by default.

1. build sandbox directory: `sudo singularity build --sandbox /RichardsonLab/processing/singularity_images/nipype_sandbox nipype_nilearn.simg`
   * _note that this step is assuming you have a nipype_nilearn.simg image already built after installing nilearn_
2. make the sandbox editable and enter: `sudo singularity shell --writable nipype_sandbox`
3. install latest version of nilearn from within python in the singularity: `/neurodocker/startup.sh python -m pip install tedana`
4. exit python `exit()` and the singularity `exit`
5. build the edited sandbox directory into a new singularity image called _nipype_nilearn.simg_: 
`sudo singularity build /RichardsonLab/processing/singularity_images/nipype_nilearn.simg nipype_sandbox`
   * _it might be easier to rename or delete the current nipype_nilearn.simg file prior to this step_

# Data and file organisation

The easiest way to ensure scripts run as expected is to mirror the data and file organisation on the EBC server, described below.

> **rawData** 
> > this folder contains the raw dicom data for each study organised into study specific folders (e.g., TEBC-5y, KMVPA).

> **preprocessedData** 
> > this folder contains all preprocessed data for each study organised into study specific folders (e.g., TEBC-5y, KMVPA). This includes the BIDS data and, usually, the nested derivatives folder that contains all fMRIPrep preprocessed data.

> **home** 
> > each user on the server should have a home folder within which users create project specific folders. On the EBC server, the home folders are located in _/EBC/home/UUN_ folders

> **processing** 
> > the shared folder on the server that is accessible to all users that contains a copy of the scripts and relevant data files. Many of these files are copied to the project directory when a user runs the [setup_project.sh](https://github.com/hrichardsonlab/fmri-analysis/blob/master/scripts/00.setup/setup_project.sh) script. These data files are organized into the following folders:
> > 
> > **atlases** - any atlas files (e.g., AAL) needed by the pipeline. At the moment, these files are needed to label clusters after running the second-level pipeline.
> > 
> > **config_files** - these files are used to specify processing options for the pipeline scripts. A template config file and a couple of examples are saved here. The template config file is intended to be used as a starting place for generating project specific config files. On the EBC server, this file already has the motion thresholds specified because this step has already been run.
> > 
> > **contrast_files** - lists all condition contrasts (e.g., _mind-body_) for a dataset. Multiple tasks can (and should) be included in the same contrasts file (e.g., sesame pixar, etc.)
> > 
> > **event_files** - describes the timing and other properties of events presented during a run. Generation of subject-specific events files might be required if stimulus presentation differed across participants and/or runs.
> > 
> > **ROI_timecourses** - averaged adult timecourses from ROIs to use at any point during the analysis, typically first-level modeling.
> > 
> > **ROIs** - any group or atlas-derived region of interest to use at any point during the analysis.
> > 
> > **scripts** - master copy of the scripts used to run analyses. On the EBC server, this also includes dMRI scripts.
> > 
> > **search_spaces** - large regions used to mask subject-level data to define functional ROIs and extract timeseries or stats. If new search spaces are generated in the course of project, they can be saved in here for future users.
> > 
> > **singularity_images** - a container with the required software and packages pre-configured to create a reproducible workflow.
> > 
> > **subj_lists** - lists of subjects passed to most of the pipeline scripts. Some of the subject lists include run information which is required for the first and second-level pipelines.
> > 
> > **templates** - MNI (typically) template files used to resample participant and ROI files to a common atlas space.
> > 
> > **tools** - shared toolboxes that are used at any point during analysis. On the EBC server, this includes dcm2bids.

# Using screen sessions

One of the benefits of using a server (other than the computational power), is that analyses can be submitted and continue to run once you've disconnected from the server. This is useful for neuroimaging analyses in particular which can take several hours or days to run. In order to do this, you will need to start a *screen* session within which you run scripts - you can then disconnect and reconnect to the screen session to check on the status of your analysis. An overview of how to use screen sessions is provided below.

* start a screen session: `screen -S <NAME>` (e.g., `screen -S firstlevel`)
* list screen sessions: `screen -list`
* detach from screen session: `ctrl-A ctrl-D` or `screen -D <NAME>`
* reattach to screen session: `screen -r <NAME>` (e.g., `screen -r firstlevel`)
* kill a screen session: `screen -XS <NAME> quit`


# Mounting folders from datastore

If you are running fMRIPrep on HERS or ebby, you will need to mount your datastore project folders yourself to avoid permissions issues.
 
**How to do that**

First make the folder on ebby that you want to map the drive to in _/RichardsonLab/preprocessedData_ (example code below). You should name the folder the same name as datastore folder.
 
`mkdir /RichardsonLab/preprocessedData/<folder_name>`
 
Second, ‎map the drive using the following command (with your datastore/UUN username and your server uid). You’ll be prompted to enter your sudo/server and then datastore password.
 
`sudo mount -t cifs -o username=<your_UUN>,uid=<your_uid>,gid=richardson_lab,domain=ED,file_mode=0777,dir_mode=0777 
//chss.datastore.ed.ac.uk/chss/ppls/groups/RichardsonLab/richardsonlab_fmri/preprocessedData/<folder_name>
/RichardsonLab/preprocessedData/<folder_name>`
 
If you want to unmount the folders at any point, use the command below (never delete anything in those folders because they’ll be deleted on datastore as well):
 
`sudo umount <folder_name>`

