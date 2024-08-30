# Checking on your jobs in HPC

##  Slurm system

These commands will help you manage and monitor your jobs in the Slurm system effectively.
Use | Command
-- | --
Running your_script.sh | `sbatch` your_script.sh
View active jobs | `squeue` --me
Cancel a job | `scancel` jobid(number)
Live running test | tail -F slurm-ID_name.out
Get detailed job info| `scontrol` show job job_id
View historical jobs| `sacct` -u your_username
Check job priority| `sprio` -u your_username

##  Torque system

These are sine useful commands to help monitor a job on a Torque system.

Use | Command
--|--
View all jobs | `qstat`
Viewing your jobs in a queue | `qstat` -u your_username
Detailed information on a job | `qstat` -l job_id