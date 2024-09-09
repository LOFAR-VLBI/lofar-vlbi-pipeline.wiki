### Overview

As the LOFAR software installation and maintenance can be quite complex, we strongly recommend the use of [Singularity (now Apptainer)](https://apptainer.org/documentation) for your data processing. This uses _containers_ which have all of the relevant software installed for you. LOFAR containers are available at [FLoCs](https://tikk3r.github.io/flocs/) and you should in general use the latest version for your specific software architecture (use the `arch` command to find out). 

### Running a container

You can launch a container one of two ways:

**Interactively**: this is useful if you need to do small jobs, or explore something for which you need LOFAR software. 

`singularity shell my_singularity_image.sif`

**To run a script**: this is useful for running the pipeline, or running jobs that do not need monitoring. 

`singularity exec my_singularity_image.sif <command or script>`

Once you enter the singularity image, whichever mode you have used, you will only have access to what is in the singularity, and whatever directories you _bind_. By default your current work directory and home directory will be _bound_, but if you have data or software somewhere else, it will not be seen.  

### A practical example
Say you have the following setup:

* `/projects/lofarvlbi/Working` is your current working directory, where you want to run your script or start a singularity shell
* `/projects/lofarvlbi/Data` is where your data is
* `/projects/lofarvlbi/Software` is where you have downloaded all of the git repositories in the [Software requirements](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/wiki/Software-and-installation#software-requirements) directory

Let's say I want to run a script called `copy_data.py` which exists in the `/projects/lofarvlbi/Software` directory, but copies data from `/projects/lofarvlbi/Data` to `/projects/lofarvlbi/Working`

To do this interactively, you need to **_bind_** both the `/projects/lofarvlbi/Software` and `/projects/lofarvlbi/Data` directories so they can be "seen" from inside the container. The `/projects/lofarvlbi/Working` directory, as your current work directory, is automatically bound. You can also bind just the parent directory, `/projects/lofarvlbi/` but if this directory is very large then it can be slow. 

Here is what you would execute:

`singularity shell --bind /projects/lofarvlbi/Software,/projects/lofarvlbi/Data /projects/lofarvlbi/Software/my_singularity_image.sif`

From there you will have an interactive command line and you will be able to run, e.g. `python3 /projects/lofarvlbi/Software/copy_data.py` .

To run this not interactively, you will use `exec` instead, and also pass the script. For example:

`singularity exec --bind /projects/lofarvlbi /projects/lofarvlbi/Software/my_singularity_image.sif python3 /projects/lofarvlbi/Software/copy_data.py`

Note that this second example shows how you would bind just the parent directory.  In this example the outcome would be the same. 

You can run some useful programmes from the singularity shell. An example is msoverview, which gives you useful details on the MS dataset:

`msoverview in=mydata.ms`

An output will list the observation details. 

You can also look at the details of the h5 solution file using:

`losoto -i myfile.h5`

Other useful programmes can be found in the [LOFAR Imaging Cookbook](https://www.google.com/url?sa=t&source=web&rct=j&opi=89978449&url=https://support.astron.nl/LOFARImagingCookbook/_downloads/80877349e8b3a78a2f93d9ddf18337e1/LOFARImagingCookbook_latest.pdf&ved=2ahUKEwje7Oy117WIAxWwRvEDHccRATUQFnoECBIQAQ&usg=AOvVaw30hM25gycQHw0HAJrUGoe_).
