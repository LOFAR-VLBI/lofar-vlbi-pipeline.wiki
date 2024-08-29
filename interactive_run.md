If you are processing LOFAR-VLBI data for the first time, it may be beneficial to run the pipeline in an interactive session rather than submitting a batch job. This approach allows you to see the output directly and interactively restart the job if it crashes.

Requesting an interactive session will vary depending on the high-performance computing (HPC) cluster you are using, so be sure to find out how to do this on your specific cluster. An example is provided below for a system using the Torque job scheduler system.

Before starting an interactive session, it may be beneficial to start a screen session, which allows the interactive session to run in the background. This way, your run will not be interrupted, as you can detach [ctrl-a ctrl-d] from and reattach (screen -r <screen session id>; screen session id can be found by listing the active screen sessions typing screen -ls) to the session as needed.

You start a screen session by typing 'screen' on terminal. Then you can start an interactive session by typing

qsub -q [queue_name] -l nodes=1:ppn=64