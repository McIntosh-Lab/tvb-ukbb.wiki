This page contains frequently asked questions and common mistakes.

* [Why does FIX (FMRIB's ICA-based Xnoiseifier) perform poorly?](https://github.com/McIntosh-Lab-RRI/tvb-ukbb/wiki/FAQ/_edit#why-does-fix-fmribs-ica-based-xnoiseifier-perform-poorly)
* [Which parcellation should I use?](https://github.com/McIntosh-Lab-RRI/tvb-ukbb/wiki/FAQ#question-2)
* [Looking for more help?](https://github.com/McIntosh-Lab-RRI/tvb-ukbb/wiki/FAQ/_edit#looking-for-more-help)

## Why does FIX (FMRIB's ICA-based Xnoiseifier) perform poorly?
FIX performance will depend on the training dataset. In our repository, we include trained-weights files for the ADNI3 and Cam-CAN datasets. If you are not processing data from these datasets, we recommend creating a trained-weights (.RData) file for FIX specific to your dataset. More information on creating the .RData file can be found in the FIX User Guide [here](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FIX/UserGuide#Training_datasets). Steps to using your own .RData file in the pipeline can be found [here](https://github.com/McIntosh-Lab-RRI/tvb-ukbb/wiki/Customizing-the-Pipeline#rdata-training-file).

## Which parcellation should I use?
The choice of parcellation depends on your research question as well as the modality and acquisition parameters of the data you have. We provide a few parcellations in our repository but you can use any parcellation you wish. More details on implementing your own parcellation can be found [here](https://github.com/McIntosh-Lab-RRI/tvb-ukbb/wiki/Customizing-the-Pipeline#parcellations).

## Looking for more help?
If you haven't been able to find the answer to your question in the wiki or in the FAQ, you may post a question in the Discussions section [here](https://github.com/McIntosh-Lab-RRI/tvb-ukbb/discussions).