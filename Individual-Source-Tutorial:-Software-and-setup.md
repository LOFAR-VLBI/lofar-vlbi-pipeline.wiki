Before you begin LOFAR-VLBI processing, you will need to make sure that you have installed all the required software and set your environment up appropriately. For the processing outlined in the current tutorial, you will need to complete the setup below.

***

## Singularity

As the LOFAR software installation and maintenance can be quite complex, we strongly recommend the use of [Singularity (now Apptainer)](https://apptainer.org/documentation) for your data processing. This uses _containers_ which have all of the relevant software installed for you. LOFAR containers are available at [FLoCs](https://tikk3r.github.io/flocs/) and you should in general use the latest version for your specific software architecture (use the `arch` command to find out). More information on Singularity images can be found at [Singularity](Singularity).

The container used to carry out the data processing in this tutorial was **v6.2.3 (Intel Sandy Bridge)**, but you should use the latest Singularity container from the [FLoCS webpage](https://tikk3r.github.io/flocs/), since these are continuously updated.

***

## Python environment 

We strongly recommend that you set up a Python environment to use for the processing, since this will ensure that all the relevant Python packages and versions will be installed for the processing will be kept in one place. We recommend using Python 3.12 to run the pipelines.

To set up a Python environment, you can use the following command, where `lofar_vlbi_processing` is the name of the environment to be created and can be changed if desired:

`python -m venv lofar-vlbi_processing`

This should create a directory with the name of your environment (e.g. `lofar_vlbi_processing`). To launch it in your terminal, use the command in your install directory:

`source lofar-vlbi_processing/bin/activate`

Once launched, you can begin to install the relevant packages.

***

## Other software

***

[Next step](Individual-Source-Tutorial%3A-Data-download)

***

[Main tutorial menu](Individual-Source-Tutorial%3A-Complex-structure-in-an-FRII-source-revealed-by-LOFAR%E2%80%90VLBI)