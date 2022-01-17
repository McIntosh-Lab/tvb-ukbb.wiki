This page contains frequently asked questions and common mistakes.

* [Why does FIX (FMRIB's ICA-based Xnoiseifier) perform poorly?](https://github.com/McIntosh-Lab-RRI/tvb-ukbb/wiki/FAQ/_edit#why-does-fix-fmribs-ica-based-xnoiseifier-perform-poorly)
* [Question 2?](https://github.com/McIntosh-Lab-RRI/tvb-ukbb/wiki/FAQ#question-2)

## Why does FIX (FMRIB's ICA-based Xnoiseifier) perform poorly?
FIX performance will depend on the training dataset. In our repository, we include trained-weights files for the ADNI3 and Cam-CAN datasets. If you are not processing data from these datasets, we recommend creating a trained-weights (.RData) file for FIX specific to your dataset. More information on creating the .RData file can be found in the FIX User Guide [here](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FIX/UserGuide#Training_datasets). Steps to using your own .RData file in the pipeline can be found [here](https://github.com/McIntosh-Lab-RRI/tvb-ukbb/wiki/Customizing-the-Pipeline#rdata-training-file).

## Question 2?
Answer.