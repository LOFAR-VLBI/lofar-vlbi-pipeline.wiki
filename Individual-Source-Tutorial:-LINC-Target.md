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

Once you have prepared the command, run it inside of a `screen` session and wait for it to complete. Like with LINC calibrator, you should see `Success: True` at the end of the output. Also, a folder should be made titled `LINC_target_L767841...` followed by the current date. Note that if you run LINC target on separate storage, the final copy of the output data back to the output directory can take a substantial amount of time, so be sure to wait for it to fully complete before closing the `screen` session or accessing the outputs.

## Inspection of results

LINC Target will start off by running A-team clipping. This step essentially predicts, based on the position of the bright ``A-team'' sources on the sky, which target data visibilities are strongly affected by these bright sources. Next, any visibilities that are predicted to contain a substantial amount of signal are flagged. The first plot LINC Target produces, which can be useful to inspect, is the **L767841_Ateam_separation.png**:

<img width="640" height="480" alt="L767841_Ateam_separation" src="https://github.com/user-attachments/assets/97620eb5-74ad-4c4f-965d-d519a127e719" />

This plot shows the elevation of both your target as well as a selection of A-team sources and Solar system objects. Most important information can be obtained from the legend of this plot, which lists the angular separation between your target and these sources. As a rule of thumb, A-team sources within 30 degrees are considered to be nearby and can be expected to affect your data. For these particular data, there are no nearby sources, so we can also expect the A-team clipping to be relatively minor. We can confirm this by inspecting the **L767841_Ateamclipper.png** plot:

<img width="640" height="480" alt="L767841_Ateamclipper" src="https://github.com/user-attachments/assets/bc429a69-a833-487a-a6dd-a0191d7b9157" />

From this plot, we can see that less than 1% of the data are flagged, meaning that the data are indeed largely unaffected. Next, LINC Target will obtain a direction-independent set of phase solutions for the Dutch part of the array. There are only two sets of solutions here: one set of phase solutions per polarization. However, multiple plots are generated from these solutions. The most complete plots, which you probably prefer to inspect, are the **L767841_ph_polXX.png** and **L767841_ph_polYY.png** plots:

<img width="894" height="618" alt="L767841_ph_polXX" src="https://github.com/user-attachments/assets/d2b5a22c-65b2-4561-a9de-2d82927e9f5f" />

<img width="894" height="618" alt="L767841_ph_polYY" src="https://github.com/user-attachments/assets/40642806-1e46-4b37-a082-f9842d62d951" />

Typically, you expect these to show relatively flat solutions for the core stations and to show some ``rainbow''-like structures for the remote stations. For our data, we see that most of the core stations are uniformly "blue", meaning that our phase solutions are close to 0 radians. The stations have different averages, which is normal. The remote stations can be difficult to evaluate as they show substantial variations and there is not a lot of space to plot these solutions. This is why it can be helpful to inspect the **L767841_ph_poldif.png** plot, which shows the difference between the XX and YY plots:

<img width="894" height="618" alt="L767841_ph_poldif" src="https://github.com/user-attachments/assets/9b432965-fa44-4629-9737-b88d2d42184f" />

As the XX and YY solutions should in principle be very similar, the poldif plot should show phase differences close to zero. Any problematic solutions will quickly become visible as deviations from zero. In this plot, we see that the core stations indeed show very flat solutions close to zero. There are a few sections for the remote stations where we see temporay deviations from zero. The clearest deviations are visible for RS210, RS310, RS409, RS508 and RS509. For now, these deviations do not appear very substantial, so we can simply proceed. If you prefer, LINC Target also produces plots of the solutions at a particular frequency. For example: **L767841_ph_freq143894958.49609375.png**:

<img width="894" height="633" alt="L767841_ph_freq143894958 49609375" src="https://github.com/user-attachments/assets/64491102-f407-4483-b41b-e5b88726b84e" />

This plot shows the phase solution as a function of time for both the polarizations (blue and orange). In general, as long as you can follow the solutions by eye, you can assume that the solutions are valid. Again, it can be useful to inspect the corresponding polarization difference plot, in this case **L767841_ph_poldif_freq143894958.49609375.png**:

<img width="894" height="633" alt="L767841_ph_poldif_freq143894958 49609375" src="https://github.com/user-attachments/assets/48eca33e-2e9f-48d1-be4e-7f80b09a6f47" />

Here, we see that the same stations as before are slightly noisier: RS210, RS310, RS409, RS508 and RS509. The same excess noise at around 1-2 hours into the observation can also be recognized. Once you are happy with the solutions, you can consider LINC Target to be successful and proceed to the next part of the processing, where we will start with VLBI.

***

[Previous step](Individual-Source-Tutorial%3A-LINC-Calibrator) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Next step](Individual-Source-Tutorial%3A-PILOT-Delay-Calibration)

***

[Main tutorial menu](Individual-Source-Tutorial%3A-Complex-structure-in-an-FRII-source-revealed-by-LOFAR%E2%80%90VLBI)