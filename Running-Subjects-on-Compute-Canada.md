

This page contains instructions for running subjects through the TVB-UKBB pipeline on Compute Canada.

## Loading the Singularity Image
```
mkdir -p /home/$USER/.local/easybuild/modules/2020/Core/freesurfer
cp <path/to/7.1.0.lua> /home/$USER/.local/easybuild/modules/2020/Core/freesurfer/
salloc --time=1:0:0 --ntasks=4 --mem=16G --nodes=1 --gres=gpu:1 --account=<account_name>
module load StdEnv/2020 gcc/9.3.0 afni/20.3.05 freesurfer/7.1.0 
module load singularity
```

## Submitting a Single Subject

Once the Singularity Image has been loaded, there are three options for submitting a single subject:
1. [Running `bb_pipeline.py` from inside the Singularity Image](https://github.com/McIntosh-Lab-RRI/tvb-ukbb/wiki/Running-Subjects-on-Compute-Canada#running-bb_pipelinepy-from-inside-the-singularity-image)
2. [Running `singularity run`](https://github.com/McIntosh-Lab-RRI/tvb-ukbb/wiki/Running-Subjects-on-Compute-Canada#running-singularity-run)
3. [Running `submit_subject.sh`](https://github.com/McIntosh-Lab-RRI/tvb-ukbb/wiki/Running-Subjects-on-Compute-Canada#running-submit_subjectsh)
<br>

### Running `bb_pipeline.py` from inside the Singularity Image

Enter the Singularity Shell:
```
singularity shell --nv -B /scratch -B /cvmfs -B /project -B ~/.Xauthority <path/to/singularity/image/file>
```

Initialize environment variables with:
```
. <path/to/tvb-ukbb/init_vars>
```

`cd` to the directory containing your subject directory (e.g. subject directory named `<subjDir>`. **<subjDir> must be the name of the subject's directory only - not the file path to that directory**).

Run the subject with
```
python <path/to/tvb-ukbb>/bb_pipeline_tools/bb_pipeline.py <subjDir>
```

<br>

### Running `singularity run`

```
singularity run --nv -B /scratch -B /cvmfs -B /project <path/to/singularity/image/file> <subjDir> <path/to/tvb-ukbb/>
```

<br>

### Running `submit_subject.sh`

```	
cd <path/to/dir/containing/subjects>
sbatch -J <subject> <path/to/submit_subject.sh> <subjDir>
```

Here is an example `submit_subject.sh` script:
```
#!/bin/bash
#SBATCH --account=<account_name>
#SBATCH --mail-user=<email_address>
#SBATCH --mail-type=FAIL
#SBATCH --gres=gpu:1
#SBATCH --cpus-per-task=6
#SBATCH --mem=32G
#SBATCH --time=0-6:00
#SBATCH --output=log_%x_%j.o
#SBATCH --error=log_%x_%j.e
	
singularity run --nv -B /scratch -B /cvmfs -B /project <path/to/singularity/image/file> ${1} <path/to/tvb-ukbb_pipeline>

```

<br>

## Batching Multiple Subjects

