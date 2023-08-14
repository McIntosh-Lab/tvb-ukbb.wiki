This page contains frequently asked questions and common mistakes.

* [Why does FIX (FMRIB's ICA-based Xnoiseifier) perform poorly?](https://github.com/McIntosh-Lab-RRI/tvb-ukbb/wiki/FAQ/_edit#why-does-fix-fmribs-ica-based-xnoiseifier-perform-poorly)
* [Which parcellation should I use?](https://github.com/McIntosh-Lab-RRI/tvb-ukbb/wiki/FAQ#question-2)
* [Can I use the structural connectivity matrices as-is?](https://github.com/McIntosh-Lab/tvb-ukbb/wiki/FAQ#can-i-use-the-structural-connectivity-matrices-as-is)
* [I need to reprocess my subject. Is there anything I need to watch out for?](https://github.com/McIntosh-Lab/tvb-ukbb/wiki/FAQ#i-need-to-reprocess-my-subject-is-there-anything-i-need-to-watch-out-for)
* [I used the reparcellation tool but received incomplete outputs. What went wrong?](https://github.com/McIntosh-Lab/tvb-ukbb/wiki/FAQ#i-used-the-reparcellation-tool-but-received-incomplete-outputs-what-went-wrong)
* [My QC Pipeline isn't running correctly. I am getting a `AttributeError: 'GLXPlatform' object has no attribute 'OSMesa'` error. ](https://github.com/McIntosh-Lab/tvb-ukbb/wiki/FAQ#my-qc-pipeline-isnt-running-correctly-i-am-getting-a-attributeerror-glxplatform-object-has-no-attribute-osmesa-error)
* [Looking for more help?](https://github.com/McIntosh-Lab-RRI/tvb-ukbb/wiki/FAQ/_edit#looking-for-more-help)

## Why does FIX (FMRIB's ICA-based Xnoiseifier) perform poorly?
FIX performance will depend on the training dataset. In our repository, we include trained-weights files for the ADNI3 and Cam-CAN datasets. If you are not processing data from these datasets, we recommend creating a trained-weights (.RData) file for FIX specific to your dataset. More information on creating the .RData file can be found in the FIX User Guide [here](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FIX/UserGuide#Training_datasets). Steps to using your own .RData file in the pipeline can be found [here](https://github.com/McIntosh-Lab-RRI/tvb-ukbb/wiki/Customizing-the-Pipeline#rdata-training-file).

## Which parcellation should I use?
The choice of parcellation depends on your research question as well as the modality and acquisition parameters of the data you have. We provide a few parcellations in our repository but you can use any parcellation you wish. More details on implementing your own parcellation can be found [here](https://github.com/McIntosh-Lab-RRI/tvb-ukbb/wiki/Customizing-the-Pipeline#parcellations).

## Can I use the structural connectivity matrices as-is?
Although the pipeline outputs are directly compatible with TheVirtualBrain, we remind users that probabilistic tractography is prone to generating spurious connections. Other than symmetrizing both the weights and tract lengths matrices, no other post-processing is performed on the structural connectivity outputs. We encourage users to consider thresholding their matrices, and we leave it up to individual users to choose the thresholding method best suited for their needs.

## I need to reprocess my subject. Is there anything I need to watch out for?
If you'd like to re-process an previously processed subject (including failed processing), you will need to clear your subject's folder so that it only contains the `rawdata` subdirectory. The exception for this requirement is when [reparcellating](https://github.com/McIntosh-Lab/tvb-ukbb/wiki/Reparcellation-Tool), in which case the subject folder can be left intact.

## I used the reparcellation tool but received incomplete outputs. What went wrong?
One possible issue/solution is the following:
The subject you are processing with the reparcellation tool MUST have been already processed with the regular pipeline and MUST contain parcellation-specific outputs with parcellation-specific filenames (for your original parcellation). If your subject has been processed by an earlier version of the regular TVB-UKBB pipeline and does not contain output files with parcellation-specific filenames, then you can rename their parcellation-specific outputs to contain the parcellation name with [bb_pipeline_tools/parcellation_filename_updater.sh](bb_pipeline_tools/parcellation_filename_updater.sh). Once the filenames are updated for your subject, you can process it with the reparcellation tool. 

## My QC Pipeline isn't running correctly. I am getting a `AttributeError: 'GLXPlatform' object has no attribute 'OSMesa'` error. 
We suggest using or adapting from the `Cam-CAN_dev_CPU` or `ADNI3_dev_CPU` branches. There are [slightly different setup instructions](https://github.com/McIntosh-Lab/tvb-ukbb/wiki/Running-Subjects-on-the-Digital-Research-Alliance-of-Canada's-infrastructure#loading-the-singularity-image) and a [corresponding container](https://github.com/McIntosh-Lab/tvb-ukbb/wiki/Installing-on-Digital-Research-Alliance-of-Canada's-infrastructure#download-the-tvb-ukbb-singularity-container) that should be used with these branches.
We are currently working on a GPU implementation of the pipeline that also addresses this error.


## Looking for more help?
If you haven't been able to find the answer to your question in the wiki or in the FAQ, you may post a question in the Discussions section [here](https://github.com/McIntosh-Lab-RRI/tvb-ukbb/discussions).