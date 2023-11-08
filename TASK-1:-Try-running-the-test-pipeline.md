Background reading: https://www.nextflow.io/docs/latest/basic.html

There are 2 of you sharing a VM. So please create a new directory for your work, e.g `mkdir yourname`

`cd` to your new directory and pull down this github repo

```
git clone https://github.com/MRC-CLIMB/modules.git
```

Navigate to the directory containing the modules `modules/modules`. These module files contain the processes which we’ll use to build the workflow. If you take a look at the files using `cat`, e.g. `cat mykrobe.nf`, you will see the processes contain the following optional definitions:

* **Tag:** Custom label for a process (makes it easier to identify a task in the nextflow logs)

* **Cpu:** Number of cpus to allocate to a task

* **Memory:** Memory allocated to a task

* **Container:** Container used to run the process. Pulled from the climb big data quay.io repository

* **PublishDir:** Declare output files to be published

And the following needed declarations:

* **Input:** The expected cardinality for the input channel(s)

* **Output:** The expected output files from a process, output channels are named using emit

* **Script:** The command/script to run


Nextflow uses input and output channels to pass data and files between processes. These channels define the execution flow of the pipeline. The script string is executed as a Bash script.


Navigate to the directory containing the test pipeline `modules/test-pipeline`. You’ll see two files: the pipeline itself `main.nf` and a config file `nextflow.config`.

Take a look at the contents of these files using `cat`. In `main.nf`, you’ll see a short workflow is defined as in the first figure in https://github.com/MRC-CLIMB/modules/wiki/Introduction-to-Nextflow-Tutorial, which uses processes from the module files found in `modules/modules`, imported using include. Channels are used to pass the input and output data between the processes. 

Open `nextflow.config` using a text editor, e.g. `nano nextflow.config`, and define the parameter for the output results directory. Try using `${baseDir}` to define the output results path (baseDir can be used as shorthand for the directory where the main workflow script is located)

We will also add a docker profile to the `nextflow.config`:
```
profiles {
  docker {

    docker.enabled = true
    docker.fixOwnership = true
    docker.runOptions = "-u \$(id -u):\$(id -g)"

  }
}
```
Now, try running the pipeline using the docker profile:
```
nextflow run main.nf -profile docker
```

Open a new terminal window and ssh back in, If you run `ls` in the `test-pipeline` directory, you’ll see a `work` directory has been created (this is the directory Nextflow uses when running the processes), and an output directory with the results from the pipeline (the `publishDir` declaration in a process identifies which output files from a process should be copied from the `work` directory to the `output` directory)

