Background reading: https://www.nextflow.io/docs/latest/channel.html#fromfilepairs

The test-pipeline pulls a pair of fastqs from the ENA for testing purposes. In the real world, we would want to pass a directory containing fastq files to the workflow.

## Step 1: Remove tbfastqs process from main.nf

Open the `main.nf` file in text editor, e.g. `nano main.nf`. Remove the `include` statement for tbfastqs and remove the tbfastqs process from the workflow itself. 


## Step 2: Add a parameter to the nextflow.config for the input fastq directory

There are 2 pairs of fastqs in `/home/ubuntu/modules/test-pipeline/test-fastqs`. We want to add this directory as a parameter to the `nextflow.config` in the `params{}` declaration. The parameter will take the general form:
```
PARAM_NAME=/PATH/GLOB_FOR_FASTQS
```
where
* **PARAM_NAME:** Set a name for the parameter

* **PATH:** Path to the fastqs. Try using baseDir to define the path
(baseDir can be used as shorthand for the directory where the main workflow script is located)

* **GLOB_FOR_FASTQS:** We need to set a glob pattern for Nextflow to identify the fastqs pairs.
Hint: Take a look at the example in https://www.nextflow.io/docs/latest/channel.html#fromfilepairs


## Step 3: Add a Channel for the input fastqs

In main.nf, add a channel for the input fastqs. In Nextflow, data is passed to processes using channels. An input channel for paired fastqs takes the following general form:
```
Channel.fromFilePairs(INPUT_PATH, OPTIONS)
       .set{ CHANNEL_NAME }
```
where
* **CHANNEL_NAME:** Set a name for the channel.

* **INPUT_PATH:** This should be the parameter you set in the config in Step 2.
To call a parameter in the main script we use `"${params.PARAM_NAME}"`, substituting in the parameter name you set in Step 2.	

* **OPTIONS:** Add in any options. For this workflow, we want to add in the option `flat: true`,
to match the cardinality set in the input declaration for the trimgalore module `tuple val(dataset_id), path(forward), path(reverse)`


## Step 4: Change the input channel for trimgalore

The input channel for the trimgalore process is set to the output of the tbfastq process, e.g. `trimgalore(tbfastqs.out.tbfastqs_out)`. This now needs to be changed to the `CHANNEL_NAME` you set in Step 3.

Now, try running the pipeline again, but this time run the pipeline in the background using the `-bg` option, and redirect the `STDOUT` to a file
```
nextflow run main.nf -profile docker -bg > task2.txt
```
You check the progress of the pipeline with `cat task2.txt`
