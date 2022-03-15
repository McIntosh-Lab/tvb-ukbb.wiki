## Dataset Specific Features

Certain features of the pipeline are built for specific datasets and are therefore only supported in specific branches of the pipeline.


### ADNI3

> #### BIANCA-informed segmentation

> Inaccuracies in the grey matter mask may arise due to the presence of white matter pathology. If T2 FLAIR images are available in your dataset, the pipeline can use outputs of white matter lesion classification (FSL’s BIANCA) to exclude any misclassified voxels from the grey matter mask and add them back to the white matter mask.


### Cam-CAN

> #### Age-specific segmentation

> Inaccuracies in the grey matter mask may arise due to the presence of white matter pathology. If T2 FLAIR images are not available in your dataset, age-specific segmentation can be used to address these inaccuracies. Age-specific image classes are used as tissue priors for each subject's grey matter segmentation.



> #### Gradient echo field maps

> Some datasets include reverse phase-encoded B0 dMRI images for estimating the field map. If this is not available in your dataset, our pipeline supports dual echo-time gradient distortion correction using FSL’s FUGUE toolbox.


> #### Task-based fMRI (tfMRI) processing

> Currently, task-based fMRI data are minimally preprocessed but not further analyzed. Support for this tfMRI processing will be added to the main branch in the near future. 


<br> 

## Unsupported Features

Currently, our pipeline does not support UKBB's [bb_QC_COG](https://github.com/McIntosh-Lab/tvb-ukbb/discussions/154), or voxel-based morphometry (VBM). Any related outputs should not be used.
