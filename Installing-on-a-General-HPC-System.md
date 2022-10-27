General and HPC installation is now relatively straightforward thanks to the encapsulation of the core software dependencies in a Singularity container. This streamlines the process for submitting subjects as jobs to a HPC cluster using a job scheduler, e.g. SLURM. If you do not already have Singularity installed on your target machine, you can check out their [installation instructions here](https://sylabs.io/guides/3.5/admin-guide/installation.html).



## Installation Steps

### Download the TVB-UKBB Singularity Container
Pull the Singularity container from the Sylabs Cloud library to wherever convenient. You can check out the [webpage for it here](https://cloud.sylabs.io/library/noahfl/tvb/tvb-ukbb).  

    singularity pull library://noahfl/tvb/tvb-ukbb:latest

### Install `git-lfs`

Install [`git-lfs`](https://git-lfs.github.com/) so large files from the repository can be downloaded properly. This only needs to be run once for your user account:

    git lfs install

### Download the TVB-UKBB pipeline

Note: the container doesn't have the repository installed into it since the container is read-only, so you have to have your own copy of the pipeline installed. Clone the git repository to wherever convenient:

    git clone https://github.com/McIntosh-Lab/tvb-ukbb.git

We release bugfixes and introduce new features on a rolling basis. If you have been working on a local version or a fork of the pipeline, please be sure to pull the most recent version of the pipeline before you run your data.

### Modify `init_vars`

Modify `init_vars` in the repository's root directory so that the appropriate environment variables point to the correct locations of your remaining installed dependencies. Here are the variables you'll most likely need to change:

    AFNIDIR

    FREESURFER_HOME (might be commented out; if so please uncomment)

    ANTSPATH


If your machine does not have a GPU, change the following to false:

    PROBTRACKX_GPU


Other variables you might want change include:

    SUBJECT_AGE_LIST

    AGE_SPECIFIC_TEMPLATE_LIST

    PARC_IMG

    PARC_LUT

    SUSCEPT_ROIS

    SUSCEPT_PARC_IMG

    TRAINING_FILE (may need to create training file yourself)


## Usage

### Running a subject

To try out the container on a subject, (modify and) try the following:

    cd /path/to/subs

    singularity run --nv -B /home /path/to/tvb-ukbb_latest.sif subject_dir /path/to/tvb-ukbb

### Using an interactive session

To run an interactive session using the container, (modify and) try the following:

    singularity shell --nv -B /home /path/to/tvb-ukbb_latest.sif

Once in the shell, source your `init_vars` file:

    . /path/to/tvb-ukbb/init_vars

Now you can run parts of the pipeline individually or use the environment interactively.

Next Steps
-----

[Visit this page](https://github.com/McIntosh-Lab/tvb-ukbb/wiki/Running-Subjects-on-a-general-HPC-cluster) for instructions for running a subject on Compute Canada.

## HPC Notes

If you'd like to see how our configuration looks for our HPC setup on Compute Canada, check out the [Compute Canada installation](https://github.com/McIntosh-Lab/tvb-ukbb/wiki/Installing-and-Basic-Usage-on-Compute-Canada) and usage page.
