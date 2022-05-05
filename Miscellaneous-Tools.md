Information about miscellaneous tools of the pipeline.

## QC_tar.sh


## tvb_merge_dwi_rawdata.sh


## bb_UKBB_to_BIDS_converter.py

## Reparcellation Tool

The TVB-UKBB pipeline generates multiple parcellation-specific outputs during the regular processing of a dataset. Users may choose to process the same subject with multiple different parcellations.

Instead of re-running the entire pipeline and needlessly repeating non-parcellation specific processing, the reparcellation pipeline only executes parcellation-specific portions of the regular pipeline. 

Reparcellation tool details can be found [here](https://github.com/McIntosh-Lab/tvb-ukbb/wiki/Reparcellation-Pipeline).