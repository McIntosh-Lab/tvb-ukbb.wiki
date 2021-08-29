
This page contains instructions for installing the TVB-UKBB pipeline for users using Compute Canada.



## Downloading the TVB-UKBB Pipeline

[git-lfs](http://git-lfs.github.com) needs to be installed and loaded in order to download some of the larger files in the pipeline from the repository:
```
module load git-lfs
git lfs install
git clone --branch <branch_of_interest> https://github.com/McIntosh-Lab-RRI/tvb-ukbb.git
```

The pipeline can also be transferred to Compute Canada from a local machine or another server using `scp`.


## Downloading the Singularity Image

The pipeline must be run from inside a Singularity image, which provides a consistent software environment with pre-loaded installations of all the required packages. The Singularity image can be downloaded [here](https://github.com/McIntosh-Lab-RRI/tvb-ukbb/wiki/Installing-on-Compute-Canada) and should be placed in an accessible location on the Compute Canada server.





Next Steps
-----

Details and instructions for customizing the pipeline to acquisitions can be found in [Customizing the Pipeline](https://github.com/McIntosh-Lab-RRI/tvb-ukbb/wiki/Customizing-the-Pipeline).
