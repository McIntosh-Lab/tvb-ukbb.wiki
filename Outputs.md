The pipeline generates TVB-ready outputs in the form of a .zip file, which contains:
* weights.txt: structural connectivity weights
* tract_lengths.txt: structural connectivity tract lengths (mm)
* time_series.txt: resting-state BOLD-fMRI ROI time series
* functional_connectivity.txt: Pearson correlation coefficient of resting-state BOLD-fMRI ROI responses
* centres.txt: ROI centroids and labels


**The order of ROIs in all the above files corresponds to the order of appearance of ROIs in your parcellation's LUT - not according to ROI number (first column of the LUT). For instance, if using TVB_SchaeferTian_220, ROIs will appear in order: LH cortex, LH subcortex, RH cortex, RH subcortex. **


_Note: Structural connectivity (weights and tract lengths) matrices are symmetrized but otherwise untouched. It is recommended that users additionally threshold their structural connectivity matrices according to their needs._