# Welcome to the lofar-vlbi-pipeline wiki!

Here you will find information on how to run workflows to produce high-resolution (sub-arcsecond) images with the International LOFAR Telescope (ILT). The workflows require [LINC](https://git.astron.nl/RD/LINC) to be run first, as it applies those solutions before starting the workflows described here. 

We **_strongly_** recommend that you read all of the documentation before starting. 

This wiki is run and maintained by the LOFAR-VLBI working group. We are an active group of people with the common goal of processing LOFAR data to produce sub-arcsecond resolution images. The group holds regular telecons every two weeks and hosts busy weeks twice per year (one in person and one online). It is a welcoming group particularly for early career researchers and a great way to learn about processing LOFAR data at high resolution. We also have a Slack workspace for informal discussions or troubleshooting. The working group is also responsible for the high-resolution aspect of the LOFAR Two-metre Sky Survey. If you are interested in joining, please let the current chair know - Leah Morabito (leah.k.morabito) @ (durham.ac.uk)

## Start here (required reading): [Pipeline philosophy](Pipeline-philosophy)

## Before you begin: things to keep in mind

* [Selecting a field](selecting-a-field)
* [Long Baseline Calibrator Survey](lbcs)
* [LoTSS coverage](lotss)
* [Download your data](download)

## Help! I've never run a LOFAR pipeline

* [Software and hardware requirements](Software-and-hardware-requirements)
* [Getting started with singularity/apptainer](singularity)
* [Running jobs on an interactive session](interactive-run)
* [Help yourself by using a queue](batch-jobs)
* [Checking on your jobs](Checking-on-your-jobs)
* [Running the pipeline](Running-the-pipeline)
* [Validating the outputs](validating-outputs)
* [Common gotchas and errors](troubleshooting)

## I already know how to run LINC in a container using a batch job on a queue

* [Software and installation](Software-and-hardware-requirements)
* [Running the pipeline](Running-the-pipeline)
* [Validating the outputs](validating-outputs)

## I'm an advanced user or a developer and want more details about the main PILOT CWL workflows

* [delay-calibration.cwl](Direction‐independent-calibration)
* [dd-calibration.cwl](direction-dependent-calibration)
* [image_intermediate_resolution.cwl](image-intermediate-resolution)
* [facet_subtract.cwl](facet-subtract)
* [facet_imaging.cwl](facet-imaging)

***

## Help sections - FAQs

* [Toil tips and tricks](toil-tips)

### Long Baseline Working Group Documentation

* [Telecon minutes](telecon-minutes)
* [Busy weeks](Busy-weeks)
* [LB memo series](LB-memos)
* [Profiling](profiling-results)
