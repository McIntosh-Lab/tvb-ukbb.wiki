

This page contains instructions for running subjects through the TVB-UKBB pipeline on Sun Grid Engine (SGE) systems. Note that you will likely need to [customize the pipeline to your dataset](https://github.com/McIntosh-Lab/tvb-ukbb/wiki/Customizing-the-Pipeline).


## Running


Following the installation example above,

1) Source the file `init_vars` to activate the conda environment and define environment variables. For example, if your pipeline is located at `/home/username/tvb-pipeline/`, simply run

`. /home/username/tvb-pipeline/tvb-ukbb/init_vars`

and your environment will be loaded.

2) `cd` to the directory containing your subject directory, e.g., `subjDir`.

3) Run a subject with

`python /home/username/tvb-pipeline/tvb-ukbb/bb_pipeline_tools/bb_pipeline.py subjDir`

4) Monitor the progress of your subject by `cd`ing to `subjDir/logs`.


## Batching