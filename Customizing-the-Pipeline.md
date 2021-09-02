
This page contains instructions for customizing the TVB-UKBB pipeline for different datasets.

Parameter settings for processing toolboxes need to be customized to the acquisitions. It is advised that you review parameter choices for FSL tools including, but not limited to, VBM, EDDY, BEDPOSTX, PROBTRACKX2, FEAT, and FIX. Also note that FIX will require a training .RData file specific to your dataset (more below). BIANCA (if you have T2 FLAIR images) will also require a manually segmented WM lesion training set.

.RData training files for FIX should be compatible with R 3.4.1. .RData files created in newer versions of R may work but there is no guarantee. It is recommended to create training files using the conda env and included R version.

Currently, gradient distortion correction, TOPUP distortion correction, NODDI,  AUTOPTX, task fMRI and susceptibility-weighted imaging processing from the original UKBiobank pipeline are either not implemented or remain untested.


## init_vars

## Parcellations

## .RData Training File

## Age-specific Templates

## Subject Ages

## BIDS-Compliant Outputs


## Image-Derived Phenotypes (IDPs)
See [Modifying IDP Generation](https://github.com/McIntosh-Lab-RRI/tvb-ukbb/wiki/Modifying-IDP-Generation)

## Quality Control (QC) Report
See [Modifying QC Generation](https://github.com/McIntosh-Lab-RRI/tvb-ukbb/wiki/Modifying-QC-Generation)

