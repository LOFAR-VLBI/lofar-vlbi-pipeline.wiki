Before you begin LOFAR-VLBI processing, you will need to make sure that you have installed all the required software and set your environment up appropriately. For the processing outlined in the current tutorial, you will need to complete the setup below.

***

## Singularity container

As the LOFAR software installation and maintenance can be quite complex, we strongly recommend the use of [Singularity (now Apptainer)](https://apptainer.org/documentation) for your data processing. This uses _containers_ which have all of the relevant software installed for you. LOFAR containers are available at [FLoCs](https://tikk3r.github.io/flocs/) and you should in general use the latest version for your specific software architecture (use the `arch` command to find out). More information on Singularity images can be found on the [Singularity](Singularity) page.

(The container used to carry out the data processing in this tutorial was **v6.2.3 (Intel Sandy Bridge)**, but you should use the latest Singularity container from the [FLoCS webpage](https://tikk3r.github.io/flocs/), since these are continuously updated.)

***

## Python environment 

We strongly recommend that you set up a Python environment to use for LOFAR-VLBI data processing, since this will ensure that all the required Python packages and versions will be kept in one place. We recommend using Python 3.12 to run the pipelines.

To set up a Python environment, you can use the following command (`lofar_vlbi_processing` is the name of the environment to be created and can be changed if desired):

`python -m venv lofar-vlbi_processing`

This should create a directory with the name of your environment (here `lofar_vlbi_processing`). To launch it in your terminal, use the command in your install directory:

`source lofar-vlbi_processing/bin/activate`

Once launched, you can begin to install the relevant packages. The following command should `pip install` the latest version of the FLoCs runner scripts for the pipelines as well their Python package dependencies. The `--no-cache` option ensures that the latest versions of the scripts will be downloaded even when you have an existing installation.

`pip install --no-cache git+https://github.com/FLOCSoft/flocs-runners.git`

***

## Other software

The LOFAR processing pipelines are organised by the Common Workflow Language (CWL), with the many scripts carrying out the processing being written in Python. 

All initial processing of the Dutch station data is carried out by the **LOFAR INitial Calibration (LINC)** pipeline. This is split into two parts: (i) LINC Calibrator, which uses a bright, well-characterised calibrator source to derive direction-independent instrumental and ionospheric corrections for all Dutch and international LOFAR stations and (ii) LINC Target, which applies the calibration solutions derived by LINC Calibrator to the target data.

The calibration and processing specific to LOFAR international station data is handled by the PILOT pipeline.

- LINC
- PILOT
- NodeJS

***

## Environment variables



***

[Next step](Individual-Source-Tutorial%3A-Data-download)

***

[Main tutorial menu](Individual-Source-Tutorial%3A-Complex-structure-in-an-FRII-source-revealed-by-LOFAR%E2%80%90VLBI)