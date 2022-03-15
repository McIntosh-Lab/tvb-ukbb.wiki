You will likely need to modify some of the following variables in [init_vars](https://github.com/McIntosh-Lab/tvb-ukbb/blob/main/init_vars) prior to running the pipeline:

* FSLDIR - Installation directory for FSL

* FSLGECUDAQ

* QUEUE_STANDARD

* QUEUE_MORE_MEM

* QUEUE_MAX_MEM

* SUBJECT_AGE_LIST - Full file path to a tab-separated values file (tsv), with each row containing a subject name (e.g. sub-102934) followed by their age in years.  

* AGE_SPECIFIC_TEMPLATE_LIST - 

* SOFTDIR

* MCROOT

* R_LIBS - Installation directory for R libraries.

* R_DIR - Installation directory for R.

* PARC_IMG - File path to parcellation image.

* PARC_LUT - File path to parcellation look-up table. Must be a tsv file.

* SUSCEPT_ROIS - File path to a masked image of signal dropout-susceptible ROIs.

* TRAINING_FILE - FIX Training File.

* SynB0 - Flag for toggling usage of Synb0-DisCo tool. Set to "y" to use SynB0.

* PE_direction - Phase encoding direction.

* topupValue - topup value. Set to a **float** (e.g. "0.1") to assign given topup value for all subjects processed by the pipeline or **empty** ("") to have the pipeline calculate topup values for each subject individually.

* topupValue_default - Default topup value for a subject if the above `topupValue` variable is set to empty and `topupValue` calculations encounter an error. Set to a **float** (e.g. "0.1") to assign given topup value for subjects encountering a `topupValue` calculation error or **empty** ("") to error out such subjects.
