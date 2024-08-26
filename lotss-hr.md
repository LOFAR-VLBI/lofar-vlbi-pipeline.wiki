Group members: Leah, Neal

# Monday

**Goal for the day:** get split-directions working with toil. 

_Progress:_  
* Neal has gotten toil-cwl-runner to work on galahad. Doing this can be quite cluster-specific, and dependent on python setup/environment (toil-cwl-runner is pip-installed)

* Leah has been using Jurjen's alternative workflow `split-directions-toil.cwl` after resolving a couple issues:
  > apptainer appears to have a bug where it will accept `APPTAINERENV_PREPEND_PATH` but it is not used correctly; the env variable `SINGULARITYENV_PREPEND_PATH` _**does**_ work with apptainer and should be used instead.

  > `--preserve-entire-environment` doesn't work -- use `--preserve-environment VAR1 VAR2 VAR3` etc for all of the `APPTAINERENV` variables

  > see issue here: https://git.astron.nl/RD/VLBI-cwl/-/issues/27 for minor changes that need to happen until VLBI-cwl is updated

* There is now a python script which can be incorporated into the monitor script which splits the `image_catalogue.csv` file into chunks of 10 and submits one split-directions-toil job per chunk; this is done as an array job and is being tested with a limit of 2 array jobs at a time.