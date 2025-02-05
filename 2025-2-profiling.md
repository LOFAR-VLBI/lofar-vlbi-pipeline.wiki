* Toil runs test set successfully consistently with SLURM and "single_machine".
   * Extracted the statistics from the pipeline into a json file run using Toil.
   * Produced a script which stores data from the statistics json file in a data structure.
   * Are working on implementing a function which takes this data structure and creates runtime plots.
* Toil cannot run on clusters which use TORQUE as a queuing system.
  * TORQUE isn't fully supported in toil: [coalesce_job_exit_codes](https://toil.readthedocs.io/en/releases-6.1.0/autoapi/toil/batchSystems/abstractGridEngineBatchSystem/index.html#toil.batchSystems.abstractGridEngineBatchSystem.AbstractGridEngineBatchSystem.Worker.coalesce_job_exit_codes) isn't implemented in the [torque wrapper](https://github.com/DataBiosphere/toil/blob/master/src/toil/batchSystems/torque.py).
  * Are working on a basic implementation. 