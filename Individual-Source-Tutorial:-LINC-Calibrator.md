## Aims of this calibration step

The first step of LOFAR data processing is to solve for any slowly-varying instrumental effects. To do this, LOFAR observations typically consist of a 10-minute scan on a well known primary calibrator, followed by your science observation, and then another 10-minute scan on a primary calibrator again. These can be the same calibrator or different calibrators, depending on which of the standard primary calibrators are best visible. Because these calibrators are both very bright and well modeled, we can quickly derive calibration solutions using a brief scan. The main effects that we aim to solve for on these primary calibrators are:

* The polarization alignment: each station will record data for both polarizations separately, which means that these can get out-of-sync. With this step, we derive the delay between these two data streams to bring them back in-sync.
* The bandpass: Due to e.g. antenna design and response of electronics, LOFAR stations have a varying sensitivity to radio emission as a function of frequency. We also need to obtain the conversion factor between the station's arbitrary intensity units and physical brightness units. Thanks to the well-known spectrum of the primary calibrator, we can derive bandpass calibration solutions which correct each station's sensitivity asa function of frequency.
* Clock offsets between stations: the international LOFAR stations are all on physically separate clocks. These are relatively stable, but can slowly drift over time. To ensure that the geometric delays of the interferometer are accurate, it is critical that the times at which radio signals are recorded at each station are accurate. Because the ionosphere also introduces a delay, this step requires clock/TEC separation. While the clock offsets introduce a phase error that scales linearly with frequency, the ionosphere causes phase offsets that scale inversely proportionally with frequency. This way, the contribution of both of these terms can be identified and separated, and the clock component is stored as calibration solutions for the target data.

We can only apply one set of calibration solutions to the target data, so we typically aim to process the data from both primary calibrator sources and then select the set that is of the highest quality. Later this page, we will discuss what to look for in the calibration inspection plots, but if in doubt, the set with the lowest fraction of flagged solutions is typically best.

## Running the calibration software

For this tutorial, we will need the data available under SAS ID `L767847`. You can download the required data sets from the LTA. The simplest way to find and stage the data is to go to "Search data" -> "Advanced search" -> "Averaging pipeline" and then search for `767847` (i.e. without the `L`).

Once you have downloaded the data, we will be using the `flocs-run` command to run this first part of the processing. We recommend running this command within a `screen` session, because it can take a little while to finish. To run `flocs-run` for a LINC calibrator data set, our command starts with

`flocs-run linc calibrator`

Next, the main mandatory argument is the path to the folder in which you have your calibrator measurement sets stored. Note: ONLY the measurement sets for one particular calibrator should be contained within this folder:

`flocs-run linc calibrator /path/to/folder/with/calibrator/data` (replace the path with the correct path on your system)

If you are running this on a cluster managed with slurm, you can also pass the relevant parameters for this to the `flocs` runner. We typically use the `cwltool` runner for LINC calibrator:

`flocs-run linc calibrator /path/to/folder/with/calibrator/data --runner cwltool --scheduler slurm --slurm-time 24:00:00 --slurm-queue <your_queues> --slurm-account <your_account>`

Finally, because LINC is very I/O intensive, it is beneficial to run LINC on high-speed storage like SSDs if you have such storage available. You can direct LINC to use such storage locations using the `rundir` argument:

`flocs-run linc calibrator /path/to/folder/with/calibrator/data --runner cwltool --scheduler slurm --slurm-time 24:00:00 --slurm-queue <your_queues> --slurm-account <your_account> --rundir /path/to/scratch/dir`

Run the above command in your `screen` session and wait for it to complete (it should take on the order of a few hours, depending on hardware). If everything goes well, you should see `Final process status is success` at the end of the output. Also, a folder should appear named `LINC_calibrator_L767847`. This folder contains all data products which we will need next. First, the folder contains another folder called `results_LINC_calibrator`. Within that folder, there is a `cal_solutions.h5` file. This contains all the calibration solutions derived by LINC target. There should also be a folder titled `inspection`. This folder contains all the inspection plots produced during the calibration, which we should assess.

## Inspection of results

### Polarization alignment

We will go through the plots in the order they are derived. The first step in the calibration is the polarization alignment. The main plots here are:

Difference in phase between the XX and YY polarizations in the data: **L767847_polalign_ph_poldif.png**
<img width="894" height="616" alt="L767847_polalign_ph_poldif" src="https://github.com/user-attachments/assets/320e3ad6-0e77-491e-8524-0aad1efedf83" />

Model obtained based on the data: **L767847_polalign.png**
<img width="894" height="616" alt="L767847_polalign" src="https://github.com/user-attachments/assets/f66b97cc-004a-4976-9b20-bb910519e31a" />

Residuals of the phase differences in the data after correction: **L767847_polalign_ph-res_poldif.png**
<img width="894" height="616" alt="L767847_polalign_ph-res_poldif" src="https://github.com/user-attachments/assets/c5c00f04-7c99-41e0-a9cf-3a671a6b54ab" />

If all goes well, the first two plots should look like each other. The first plot can contain a bit of noise, depending on the data quality. The second plot shows a linear trend of phase as a function of frequency fitted through the data. After applying this correction, the third plot is obtained. The phases in this plot should be entirely uniform. Usually, only the `ph-res-poldif` plot needs to be inspected.

### Bandpass

Next, we get to the bandpass. There are a few different visualizations of the same solutions here, but the two most useful are probably:

The joint bandpass calibration solutions for one polarization: **L767847_bandpass_time5087249202.00278_polXX.png**
<img width="894" height="684" alt="L767847_bandpass_time5087249202 00278_polXX" src="https://github.com/user-attachments/assets/8283d4f8-acbe-4ba6-9120-64153d665a4c" />

And the bandpass plotted separately for both polarizations: **L767847_bandpass_time5087249202.00278.png**
<img width="894" height="616" alt="L767847_bandpass_time5087249202 00278" src="https://github.com/user-attachments/assets/534e767b-70fa-48c9-967a-b5c75f987d60" />

The bandpasses should be relatively smooth as a function of frequency, although above 168 MHz there is a step-like pattern expected due to gaps between subbands. The Dutch stations should all show a relatively low sensitivity. Most of the international stations should be more sensitive as they are physically larger. Two of the Polish stations, however, are not full-size international stations. Therefore, they are typically of intermediate sensitivity. The two polarizations should also not show large differences.

### Clock offsets

Finally, there is the clock/TEC separation. LINC calibrator will first derive phase solutions:

**L767847_ion_ph.png**
<img width="894" height="616" alt="L767847_ion_ph" src="https://github.com/user-attachments/assets/2c0cb5c6-d594-4002-9261-f857111e77f7" />

This plot shows the phases varying as a function of time and frequency. It is okay if these vary strongly, but they should ideally be smooth. Next, LINC calibrator will derive two plots from this:

The clock offsets (constant in time): **L767847_clock.png**
<img width="894" height="637" alt="L767847_clock" src="https://github.com/user-attachments/assets/6999d17a-e4a1-4271-8709-363f10839585" />

and the total electron content (TEC) of the ionosphere: **L767847_tec.png**

These can vary as a function of time, but should do so smoothly. Note that only the clock offsets are stored and transfered to the science target. Finally, both of these terms are again converted to phases and removed from the total phases:

Phase residuals: **L767847_ion_ph-res.png**
<img width="894" height="616" alt="L767847_ion_ph-res" src="https://github.com/user-attachments/assets/95a03ca3-c8cd-4e46-b659-e87dd738a484" />

This should show uniform phases as a function of time and frequency per station. Unlike with the polarization alignment, they are not expected to be flat at a phase of zero. As long as they are constant, everything is in order. In this example, the three Polish stations clearly show some problems, but this is not critical as it will not strongly affect the derived clock offsets. However, you can subtle see that it causes some "curvature" in the plot, where the phases at low and high frequencies are higher than those at intermediate frequencies. You will likely be able to recognize this later in the processing.

In this tutorial, we are only running LINC calibrator on one data set, but in most real scenarios you would run both of the available calibrator. In that case, inspect both of your LINC calibrator outputs and decide which one is best.

***

[Previous step](Individual-Source-Tutorial%3A-Data-download) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Next step](Individual-Source-Tutorial%3A-LINC-Target)

***

[Main tutorial menu](Individual-Source-Tutorial%3A-Complex-structure-in-an-FRII-source-revealed-by-LOFAR%E2%80%90VLBI)