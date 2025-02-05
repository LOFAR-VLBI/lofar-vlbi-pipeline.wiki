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