Background reading: 
1. https://www.nextflow.io/docs/latest/channel.html#frompath
2. https://www.nextflow.io/docs/latest/operator.html#tolist

Kraken2 requires as input a reference database in order to assign species IDs to a sample. We will need to create an input channel for this database.


## Step 1: Add a parameter for the path to the kraken2 database
Add a new parameter to the `nextflow.config` for the kraken2 database path

The path to the kraken2 database can be found at `/home/ubuntu/modules/test-pipeline/kraken2`. The kraken2 database files have the extension `.k2d`, use this information to construct a parameter for the kraken2 database path.


## Step 2: Create a channel for the database 

In `main.nf` create a channel for the kraken2 database files. This time use the `Channel.fromPath` directive (https://www.nextflow.io/docs/latest/channel.html#frompath), using the parameter you set in step 1 as the path.

## Step 3: Add the kraken2 process to the workflow

Add the kraken2 process defined in `modules/kraken2.nf` to the main workflow. Kraken2 will take 2 input channels: the output from trimgalore `trimgalore_out`, and the kraken2 database channel from step 2. The operator `.toList()` is needed for the kraken2 database channel (this will emit the kraken2 database files as a single item).

##
Once you've completed the above steps, try running the workflow again. Your workflow should now resemble the second figure in https://github.com/MRC-CLIMB/modules/wiki/Introduction-to-Nextflow-Tutorial
