Background reading: 

1. https://www.nextflow.io/docs/latest/config.html#scope-docker
1. https://www.nextflow.io/docs/latest/config.html#scope-singularity

Similarly, to the docker profile defined in the `nextflow.config`, we’re next going to add in a singularity profile.

Declare a `singularity{}` profile in `nextflow.config`. Add in the following settings (with flags set to true):
```
enabled
autoMounts
```

We also want to define a `cacheDir` for Singularity. Singularity images take the form of .sif files, by default Nextflow will cache these images files in the `work` directory. Instead use the `cacheDir` setting to set the cache location to `${baseDir}/singularity`

Try running the pipeline again (remember to use `-bg` and redirect `STDOUT` to an output file), only this time set the profile to `singularity`

If you check the `cacheDir`, you’ll see Nextflow/Singularity has created .sif image files (these have been converted from the original docker images).
