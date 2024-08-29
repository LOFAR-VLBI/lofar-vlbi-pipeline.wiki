If you are processing LOFAR-VLBI data for the first time, it may be beneficial to run the pipeline in an interactive session rather than submitting a batch job. This approach allows you to see the output directly and interactively restart the job if it crashes.

Requesting an interactive session will vary depending on the high-performance computing (HPC) cluster you are using, so be sure to find out how to do this on your specific cluster.

Before starting an interactive session, it may be beneficial to start a screen session, which allows the interactive session to run in the background. This way, your run will not be interrupted, as you can detach [ctrl-a ctrl-d] from and reattach (screen -r <screen session id>; screen session id can be found by listing the active screen sessions typing screen -ls) to the session as needed. You start a screen session by typing 'screen' on terminal. 

If you are using **Torque job** scheduler you can start an interactive session by requesting a single node with 64 cores:

qsub -I -queue [queue_name] -l nodes=1:ppn=64 

If you are using **Slurm job** scheduler you can start an interactive session by requesting a single node with 64 cores:

srun --ntasks=1 --cpus-per-task=64 --partition=[partition_name] --pty bash

If the requested resources are available, you will be allocated a node. 

Now you can change the working directory to start the processing. The following example 
