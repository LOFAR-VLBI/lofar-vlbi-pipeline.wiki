# VLBI-CWL PROFILING

## Goal
The main goal of this working group is to produce user-ready plots for profiling the VLBI-CWL pipeline. These plots will show, for each step of the pipeline, the time, memory, and CPU consumption, extracted from the Toil statistics. 

## Toil
* Toil runs test set successfully consistently with SLURM and "single_machine".
   * Extracted the statistics from the pipeline into a json file run using Toil.
   * Produced a script which stores data from the statistics json file in a data structure.
   * Are working on implementing a function which takes this data structure and creates runtime plots.
* Toil cannot run on clusters which use TORQUE as a queuing system.
  * TORQUE isn't fully supported in toil: [coalesce_job_exit_codes](https://toil.readthedocs.io/en/releases-6.1.0/autoapi/toil/batchSystems/abstractGridEngineBatchSystem/index.html#toil.batchSystems.abstractGridEngineBatchSystem.AbstractGridEngineBatchSystem.Worker.coalesce_job_exit_codes) isn't implemented in the [torque wrapper](https://github.com/DataBiosphere/toil/blob/master/src/toil/batchSystems/torque.py).
  * Are working on a basic implementation.


## General instructions

Statistic files used for this work are stored in the directory selected for Toil using the command `--jobStore`. Within the directory, a json file can be created to store all the statistics using the following command
```
> toil stats --raw ${JOBSTORE_DIR} > ${STATS_DIR}/${WORKFLOW_NAME}.stats.json || true
```
The output json file contains, for each step of the pipeline, time, memory, and CPU information. It can be processed by a Python script that will allow to plot all these quantities in a more clear and fancy way.

## First result
The following is a quick example of a possible plot, showing the clock time in seconds for each step of the pipeline.
<img width="1514" alt="Screenshot 2025-02-05 at 17 29 36" src="https://github.com/user-attachments/assets/fa0d06cb-7ea8-423d-8ada-6a313130e749" />
<br>
The same plot can be produced to show memory and CPU stats (to be done).

## Embedding Pyprofqueue

More detailed profiling information can hopefully be extracted using [PyProfQueue](https://github.com/uksrc-developers/PyProfQueue).
PyProfQueue assumes that SLURM jobs are submitted through a batch script, which it uses to insert profiling code.
Unfortunately, toil internally constructs a command line string, which it then submits to sbatch using a subprocess (see figure).
Sbatch then creates a virtual batch script, which resides in memory and cannot be accessed externally.
<img width="1514" alt="Profiling scheme" src="https://github.com/user-attachments/assets/f33253fc-e353-4bb9-aa9d-092f9de74cdf" />
PyProfQueue cannot be embedded into this without altering the toil source code.

Alternatively, a wrapper script can be made which employs a type of shadowing for the sbatch command.
The script would intercept the command line string, extract all relevant parameters from it and construct a real (non-virtual) batch script.
This batch script can then be supplied to PyProfQueue, which can then handle the profiling.
It should then be possible to extract the profiling information per job.

The following tasks have to be completed before 
* Write a wrapper script which overwrites the sbatch command which is used by slurm.
* Extract all parameters from the command line string described above and construct a batch script for PyProfQueue (PyProfQueue can be imported into the wrapper script). (Probably the simplest task; currently in progress).
* Allow PyProfQueue to perform the batch submission and profiling, and extract the profiling information afterwards.
* Ensure that all relevant exit codes are passed back to toil.

An important caveat is that PyProfQueue appears to be designed to extract a single batch job.
It isn't clear if it is possible (or straightforward) to combine the data from several batch jobs (e.g. several A-team clipping steps done in parallel).