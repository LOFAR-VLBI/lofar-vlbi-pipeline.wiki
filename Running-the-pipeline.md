# Overview
You will need to run workflows from [LINC](https://git.astron.nl/RD/LINC) and from [PILOT](https://github.com/LOFAR-VLBI/pilot). Please assess the quality of the LINC outputs before starting PILOT. 

## Running workflows
We strongly recommend using the runners from [flocs](https://github.com/tikk3r/flocs) to set up and run your workflows. This can be used with both LINC and PILOT workflows. More detailed information about them can be found on the [FLoCs homepage](https://tikk3r.github.io/flocs/), but in short the runners manage the environment, create the required JSON input configuration file and deal with CWL on your behalf.

### Generating input configurations with FLoCs
If you are only interested in generating the input JSON file, then `flocs-run` is used, with the addition of `--config-only`. Its input arguments are all the settings that the main CWL workflows of the pipelines take as well, with the addition of a data directory pointing to where the input data is stored. As an example, generating an input JSON for LINC Target would look like this:

```bash
export LINC_DATA_ROOT=/path/to/LINC
export VLBI_DATA_ROOT=/path/to/PILOT
flocs-run LINC target --config-only /path/to/my/data/ /path/to/linc/calibrator/cal_solutions.h5
```
The `LINC_DATA_ROOT` and `VLBI_DATA_ROOT` environment variables _have_ to be set.

### Running full pipelines with FLoCs
For full instructions, please read the [flocs runner documentation](https://tikk3r.github.io/flocs/docs/using-flocs.html). To make flocs runners available, they have to be installed via `pip install git+https://github.com/tikk3r/flocs.git`. Your environment will have to be set up in such a way that the containers can be found locally. See [flocs Apptainer instructions](https://tikk3r.github.io/flocs/docs/using-flocs.html#using-an-apptainer-container) for instructions on how to set this up. To do a full run of e.g. LINC Target in its most basic form, you can then do:

```bash
export LINC_DATA_ROOT=/path/to/LINC
export VLBI_DATA_ROOT=/path/to/PILOT
flocs-run LINC target /path/to/my/data /path/to/linc/calibrator/cal_solutions.h5
```

This will run the LINC Target workflow on data in `/path/to/my/data/`. Pipeline options can be passed directly to the runner. If you want to lower the allowed fraction of unflagged data, for example, you can run

```bash
flocs-run LINC target --min-unflagged-fraction 0.05 /path/to/my/data /path/to/linc/calibrator/cal_solutions.h5
```

See `flocs-run --help` for the supported pipelines. For respective "sub pipelines" simply call help on a pipeline. For example:

```bash
$ flocs-run vlbi --help
                                                                                              
 Usage: flocs-run vlbi [OPTIONS] COMMAND [ARGS]...                                            
                                                                                              
╭─ Options ──────────────────────────────────────────────────────────────────────────────────╮
│ --help          Show this message and exit.                                                │
╰────────────────────────────────────────────────────────────────────────────────────────────╯
╭─ Commands ─────────────────────────────────────────────────────────────────────────────────╮
│ delay-calibration                                                                          │
│ split-direction                                                                            │
│ setup                                                                                      │
│ concatenate-flag                                                                           │
│ phaseup-concat                                                                             │
╰────────────────────────────────────────────────────────────────────────────────────────────╯
```

Flocs supports both cwltool and Toil, and can interact with Slurm.

## Running LINC
For excessive information on how to setup a LINC pipeline visit [the LINC documentation](https://linc.readthedocs.io/en/latest/index.html)

* **LINC Calibrator**. The defaults for this pipeline will include the international stations, and you should not need to modify anything. Please be aware that high resolution models are only available for: 3C196, 3C295, and 3C48. Any other calibrator will produce incorrect bandpass solutions and cannot be used. 

* **LINC Target**.  Run this with all of the defaults. You may find that you need to flag a station; this is fine. LINC target will process only the Dutch array, **do not** modify it to include the international stations.

### Assessment of LINC output

The LINC-CAL/TARGET output consists of the solution file and inspection plots.

Phase solution plot for calibrator (fr_ph_poldif). Ideally, all the outputs should be ~0. You can flag any antennas that produce too much noise.

![fr_ph_poldif](https://github.com/user-attachments/assets/8656a160-f863-4259-9a21-cf8f731d29cf)


One of amplitude solution plots for calibrator (ampAFlag_polXX).

![ampAFlag_polXX](https://github.com/user-attachments/assets/386cd202-5afd-4f84-9b4e-20021451298f)

For target run you also get the unflagged_fraction plot - you want the majority of your data to be unflagged (usable). The data points above ~168 MHz are usually of a worse quality so we recommend not to include them in the dataset for your runs.

![unflagged_fraction](https://github.com/user-attachments/assets/bf77a095-4679-46ec-b18a-2af4e42121e3)

It's also important that your target isn't too close to the brightest radio sources that can render your data unusable.

![Ateam_separation](https://github.com/user-attachments/assets/8f4522e4-6246-4232-a3f7-b36055c09b03)


NEEDS TO BE UPDATED: EXAMPLE GOOD AND BAD SOLUTIONS FOR LINC-CAL and LINC-TARGET. INFORMATION FROM FLAGGING LOG. 

## Running the LOFAR-VLBI pipeline

There are two main calibration workflows: 

 - **delay-calibration**  which 
    - applies LINC solutions to target data if they were not applied yet during LINC target,
    - (optionally) subtracts sources outside the 2.5x.2.5 degrees field of view using output from the DDF-pipeline,
    - creates an averaged MeasurementSet phase-shifted to a given delay calibrator,
    - performs the direction independent calibration of the international antenna array based in this phase-shifted data,
    - performs validation on the output.

 - **dd-calibration**  which
     - splits MeasurementSet formatted data into various target directions,
     - applies delay calibrator solutions if they were not applied yet during the delay-calibration workflow,
     - (optionally) selects the sources with enough S/N for self-calibration,
     - performs self-calibration on the target directions using automatically generated configuration files,
     - performs validation on the output data.

There are three main wide-field imaging workflows:

 - **image_intermediate_resolution.cwl**  which
     - applies averaging on the full MeasurementSets for 1.2" imaging,
     - performs 1.2" wide-field imaging,
     - performs validation on the output data.

 - **facet_subtract.cwl**  which
     - predicts all sources from all facets,
     - splits the MeasurementSets in individual datasets corresponding to each facet,
     - subtract sources outside each facet,
     - applies direction-dependent calibration solutions

 - **facet_imaging.cwl**  which
     - calculates images sizes for each facet,
     - performs imaging,
     - and mosaicing

## <u>**1. To run the pipeline according to a minimum standard**<u>

### Module 0: pipeline preparation

There are five directories/paths needs defining:

**INSTALL_DIR** = where the pipeline is (i.e., `PILOT`) <br>
**INPUT_DIR** = the folder must contain the observation data in MeasurementSet (MS) format, solution tables generated by the LOFAR Initial Calibration (LINC) pipeline, and a catalogue containing a suitable delay calibrator in CSV format are <br>
**WORK_DIR** = the intermediate files produced during pipeline operation will be saved <br>
**OUTPUT_DIR** = the data products produced by the pipeline will be saved  <br>
**LOG_DIR** = the logfiles will be saved 

```
#!/usr/bin/bash

# Set the installation directory
export INSTALL_DIR=/path/to/your/pipeline

# Set the input directory
export INPUT_DIR=/path/to/your/dataset

# Set the working directory (to be created by you)
export WORK_DIR=/path/to/your/working/directory

# Set the output directory (to be created by you)
export OUTPUT_DIR=/path/to/your/output/directory/

# Set the log directory (to be created by you)
export LOG_DIR=/path/to/your/log/directory
```

In the ${INSTALL_DIR}/PILOT directory you will see workflows and subworkflows folders that contain pipeline tools. To find out more about each subworkflow and its steps please visit: [VLBI-cwl home page](https://git.astron.nl/RD/VLBI-cwl/-/wikis/home). 

The workflows expect to read ```input.yaml``` files which contain information about your dataset, calibration solution files etc. These can be generated using generate_input.sh file (it can be found in the pipeline directory: INSTALL_DIR/vlbi/scripts folder) which takes only 2 arguments: INPUT_DIR and INSTALL_DIR. It can be run in the following way:

`bash ${INSTALL_DIR}/vlbi/scripts/generate_input.sh ${INPUT_DIR} ${INSTALL_DIR}`

This will generate `input.yaml` file that will be saved in the current working directory.


## <u>**2. To run the pipeline using the runners**<u>

### Module 1 .... 

Before running the pipeline, you should check:

* If there are any bad stations flagged by LINC Target (or identified from LINC Target as needing to be flagged). FRITS TO UPDATE `create_ms_list.py` has the `XXXX` flag to do this.

## Trying a different Delay Calibrator

If you find that the delay calibrator selected by the pipeline is not adequate, or you wish to try a different LBCS source, you can do this with a little manual input.

Next, you need to modify (or insert) the delay_calibrators.csv file, which can be found in the results directory of your runtime directory. It is also possible to point to this file with 
```
-e"--delay_calibrator={PATH TO FILE}/delay_calibrators.csv"
``` 
when running delay calibration, which ensures your correct delay_calibrators.csv is used even if `plot_field.py` is run within `PILOT`.

The name of the file must be delay_calibrators.csv and the following comma separated values, including the header, are required:
```
Source_id,RA,DEC
```
By default, the pipeline will have processed the first entry in the catalogue, which is sorted by increasing distance from the phase centre. If you wish to try the next source, simply delete the first entry and restart the pipeline after modifying the statefile / removing the delay_solve directory as described above.

## Testing
### Subbands
Running over a full data set takes a significant amount of time. If you are adjusting some settings and testing then it is beneficial to run a subset of measurement sets. To do this, copy some measurement sets into a new data directory and call in the new data directory. There should be about a minimum of 10 measurement sets to ensure all stages work properly.

To check that the run has got the correct measurement subset, you can look at the `mslist_VLBI_delay_calibration.json` where it should only list the measurement sets you have copied into your new directory.