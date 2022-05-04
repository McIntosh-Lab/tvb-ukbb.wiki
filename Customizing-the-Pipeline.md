
This page contains instructions for customizing the TVB-UKBB pipeline for different datasets.

Parameter settings for processing toolboxes need to be customized to the acquisitions. It is advised that you review parameter choices for FSL tools including, but not limited to, VBM, EDDY, BEDPOSTX, PROBTRACKX2, FEAT, and FIX. BIANCA (if you have T2 FLAIR images) will also require a manually segmented WM lesion training set.

Currently, gradient distortion correction, NODDI,  AUTOPTX, task fMRI and susceptibility-weighted imaging processing from the original UKBiobank pipeline are either not implemented or remain untested.


## init_vars file
`init_vars` is the file where most of the model configuration is specified and instantiated as BASH environment variables prior to execution. For more information on customizing and configuring `init_vars`, visit the [Modifying init_vars wiki page](https://github.com/McIntosh-Lab/tvb-ukbb/wiki/Modifying-init_vars).

## Parcellations
We provide some parcellations in `/templates/parcellations` but you may use any brain parcellation you wish with the TVB-UKBB pipeline. Your parcellation should be a NIFTI image of gray matter ROIs specified on FSL's MNI152 1mm template and placed in `/templates/parcellations`. A tab-separated look-up table with ROI label intensities and ROI names must also be provided in the same directory. Both the parcellation and look-up table should be referenced appropriately in the `init_vars` file.

If you also wish to compute the temporal signal-to-noise ratio of highly susceptible areas separately from the rest of the brain (part of the IDP pipeline), you must also provide a mask of those areas and place it in `/templates/parcellations`. Its filename must also be specified in the `init_vars` file. This mask is typically created using some subset of ROIs from the parcellation image.

You may also want to run the pipeline on an already processed subject using a different parcellation. In that case, check out the page on running the reparcellation script.

## .RData Training File
FIX works best with a trained-weights (.RData) file that is specific to your dataset. Steps for creating one are described in the FIX User Guide [here](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FIX/UserGuide#Training_datasets).

.RData training files for FIX should be compatible with R 3.4.1. .RData files created in newer versions of R may work but there is no guarantee. We recommend that you create training files using the conda env and included R version.

Your .RData file should be placed in `bb_functional_pipeline/bb_fix_dir/training_files` and referenced appropriately in the `init_vars` file.

## Age-specific Templates
Currently, age-specific priors are used in the `Cam-CAN` branch for tissue segmentation. In this implementation, a tab-separated file containing subject IDs and ages must be specified.


## BIDS-Compliant Outputs


## Image-Derived Phenotypes (IDPs)
See [Modifying IDP Generation](https://github.com/McIntosh-Lab-RRI/tvb-ukbb/wiki/Modifying-IDP-Generation)

## Quality Control (QC) Report
See [Modifying QC Generation](https://github.com/McIntosh-Lab-RRI/tvb-ukbb/wiki/Modifying-QC-Generation)

