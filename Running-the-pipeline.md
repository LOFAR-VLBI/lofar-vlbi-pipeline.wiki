# Overview

To produce high resolution images, there are four workflows you need to run.
Two of these are from [LINC](https://git.astron.nl/RD/LINC) and two are from the [LOFAR-VLBI](https://git.astron.nl/RD/VLBI-cwl) pipeline.
After you finish running the [LINC](https://git.astron.nl/RD/LINC) pipeline, you will need to assess the outputs before starting the [LOFAR-VLBI](https://github.com/lmorabit/lofar-vlbi) pipeline.
These sections are described in more detail below.

## Running LINC
For excessive information on how to setup a LINC pipeline visit [the LINC documentation](https://linc.readthedocs.io/en/latest/index.html)

* **LINC Calibrator**. The defaults for this pipeline will include the international stations, and you should not need to modify anything. Please be aware that high resolution models are only available for: 3C196, 3C295, and 3C48. Any other calibrator will produce incorrect bandpass solutions and cannot be used. 

* **LINC Target**.  Run this with all of the defaults. You may find that you need to flag a station; this is fine. LINC target will process only the Dutch array, **do not** modify it to include the international stations.

### Assessment of LINC output

NEEDS TO BE UPDATED: EXAMPLE GOOD AND BAD SOLUTIONS FOR LINC-CAL and LINC-TARGET. INFORMATION FROM FLAGGING LOG. 

## Running the LOFAR-VLBI pipeline

Before running the pipeline, you should check:

* If there are any bad stations flagged by prefactor.
  These will need to be manually input into the parsets.
  Follow exactly the syntax for the example given in the parset.
* Check the rest of the "Please update these parameters" section.
  Comments in the parset(s) describe what they are.
* Optional: if you have run the ddf-pipeline, please update the DDF options as well.
  If you are only using the catalogue, update the `lotss_skymodel` parameter to point to your output file.

## Trying a different Delay Calibrator

If you find that the delay calibrator selected by the pipeline is not adequate, or you wish to try a different LBCS source, you can do this with a little manual input.

Next, you need to modify (or insert) the delay_calibrators.csv file, which can be found in the results directory of your runtime directory.
The name of the file must be delay_calibrators.csv and the following comma separated values, including the header, are required:
```
Source_id,RA,DEC
```
By default, the pipeline will have processed the first entry in the catalogue, which is sorted by increasing distance from the phase centre. If you wish to try the next source, simply delete the first entry and restart the pipeline after modifying the statefile / removing the delay_solve directory as described above.