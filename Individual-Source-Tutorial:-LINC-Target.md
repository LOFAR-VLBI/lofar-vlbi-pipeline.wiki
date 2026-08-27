## Aims of this calibration step

Once you have run LINC Calibrator, it is time to run the next step of the processing: LINC Target.

This step of the calibration is the first to operate on the actual science observation and intends to perform the basic steps required to prepare the data for low-resolution imaging. So, in principle, it mainly considers the Dutch part of the international LOFAR telescope.

First, it applies the previously derived calibration solutions to all of the target data. Next, it runs A-team clipping to flag visibilities that are strongly affected by nearby bright sources. Finally, it will perform a single phase-only calibration cycle for the Dutch stations against a sky model obtained from either TGSS or LoTSS. This results in a direction-independent (DI) calibration. In principle, different directions within the field of view require separate solutions as the stations will be looking through a physically separate part of the ionosphere in these directions. We will be running LINC target in its "VLBI mode", which keeps the data in a format we can later use for VLBI.

## Running the calibration software

As usual, we will be using the `flocs` runners to manage this step. We recommend running this inside a `screen` session because it will take several hours to complete. The basis of this command is:

`flocs-run linc target`

Next, we pass the two required arguments: the folder in which our target data is located as well as the calibration solutions from LINC calibrator:

`flocs-run linc target /path/to/folder/with/data/ --cal-solutions=/path/to/LINC_calibrator_L*/results_LINC_calibrator/cal_solutions.h5`

For our purposes, we also need an argument to enable the VLBI mode:

`flocs-run linc target /path/to/folder/with/data/ --cal-solutions=/path/to/LINC_calibrator_L*/results_LINC_calibrator/cal_solutions.h5 --output-fullres-data`

If you are running this on a cluster managed with slurm, you can also pass the relevant parameters for this to the `flocs` runner:

`flocs-run linc target /path/to/folder/with/data/ --cal-solutions=/path/to/LINC_calibrator_L*/results_LINC_calibrator/cal_solutions.h5 --output-fullres-data --scheduler slurm --slurm-time 24:00:00 --slurm-queue <your_queues> --slurm-account <your_account>`

We recommend running LINC with `toil` if possible, but `cwltool` is also an option. You can indicate this as follows:

`flocs-run linc target /path/to/folder/with/data/ --cal-solutions=/path/to/LINC_calibrator_L*/results_LINC_calibrator/cal_solutions.h5 --output-fullres-data --scheduler slurm --slurm-time 24:00:00 --slurm-queue <your_queues> --slurm-account <your_account> --runner toil`

Finally, because LINC is very I/O intensive, it is beneficial to run LINC on high-speed storage like SSDs if you have such storage available. You can direct LINC to use such storage locations using the `rundir` argument:

`flocs-run linc target /path/to/folder/with/data/ --cal-solutions=/path/to/LINC_calibrator_L*/results_LINC_calibrator/cal_solutions.h5 --output-fullres-data --scheduler slurm --slurm-time 24:00:00 --slurm-queue <your_queues> --slurm-account <your_account> --runner toil --rundir /path/to/scratch/dir`

## Inspection of results

***

[Previous step](Individual-Source-Tutorial%3A-LINC-Calibrator) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Next step](Individual-Source-Tutorial%3A-PILOT-Delay-Calibration)

***

[Main tutorial menu](Individual-Source-Tutorial%3A-Complex-structure-in-an-FRII-source-revealed-by-LOFAR%E2%80%90VLBI)