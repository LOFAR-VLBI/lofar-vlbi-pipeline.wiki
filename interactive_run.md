If you are processing LOFAR-VLBI data for the first time, it will be convenient if you run the pipeline in an interactive session rather than submitting a batch job. This approach allows you to see the output directly and interactively restart the job if it crashes.

Before starting an interactive session, it will be beneficial to start a terminal multiplexer (e.g. **screen** or **tmux**) session, which allows the interactive session to run in the background. This way, your run will not be interrupted.

1. Screen session
    - `screen`            Start a screen session. 
    - `screen -s my_name` When starting a new screen session, you can assign it a name to easily identify it later.
    - `Ctrl+a Ctrl+d`     Detach the screen session from a terminal.
    - `screen -ls`        List all the screen sessions.
    - `screen -r name`    Reattach the required session again.
    - `screen -h`         explores various commands inside the screen.
    
2. Tmux session (alternative to screen with additional features and a more flexible configuration)
    - Visit: [refer here](https://www.themoderncoder.com/simple-tmux-cheatsheet/)


Requesting an interactive session will vary depending on the high-performance computing (HPC) cluster you are using, so be sure to find out how to do this on your specific cluster.
Here is the example for Torque system and Slurm system:

1. Torque system
    - If you are using Torque job scheduler you can start an interactive session by requesting a single node with 64 cores:\
      `qsub -I -queue [queue_name] -l nodes=1:ppn=64`
    - If the requested resources are available, you will be allocated a node. 
    
2. Slurm system
    - If you are using **Slurm job** scheduler you can start an interactive session by requesting a single node with 64 cores:\
      `srun --ntasks=1 --cpus-per-task=64 --partition=[partition_name] --pty bash`
