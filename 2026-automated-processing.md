## LoTSS-HR DR2 updates

Group members: **Roland Timmerman, Jonny Pierce**

***

In preparation for LoTSS-HR DR2, there are several improvements and bug-fixes which we aim to implement before running DR2 processing at scale:

**Improvements:**

* We want to switch to using FLoCs runners to reduce the amount of custom logic in `autoPILOT` and automatically benefit from updates.
* We re-structured the code to ease future maintenance
* We updated to the latest version of `PILOT` to improve the quality of the automatic DI calibration
* We need to revise the self-calibration of the targeted sources to be more efficient with core hours
* We incorporated the cataloguing in the fully automated processing
* We are looking at improving the strategy used for the DD-calibration, to also include peeling of bright nearby sources, which are particularly problematic for postage-stamp imaging like in LoTSS-HR
* We needed to update the priority of fields in the database to align with our DR2 goals

**Bug fixes:**

* For the astrometry, point sources that were significantly offset from the main population were excluded from the fit. However, they were not excluded from the flux scale fit...

These above items required substantial re-writes of `autoPILOT`. These have in part already been implemented in the weeks leading up to the busy week, and have now been tested on real data. In summary, the code now uses threading to run the `flocs` runners. We have tested a field and updated all the required bookkeeping to ensure the monitor script can manage the work. The code has now been tested and verified up to the Delay Calibration step.

## Setting up LoTSS-HR processing on Herts

In order to add to the available compute for carrying out the automated processing, we have been getting the latest version of the monitor script up and running on the University of Hertfordshire cluster. This is currently being tested with the field P192+25.

All the initial setup has gone fine, and the script seems to run as expected. However, the LINC Target processing currently crashes at the `plot_demix` step from `prep.cwl` -- the pipeline decides that demixing is required due to proximity to Virgo A -- where we have identified an error with the CWL logic for concatenating the log files (it expects only one log file but many are in fact produced) . We have set a run going with `--no-demix` option added to the `flocs-run` command for now, but a broader question is whether we want to add this to the autoPILOT scripts since demixing has been problematic in other ways before. 

The good news is that the monitor script structure seems to be working fine, and we should be able to continue processing LoTSS-HR on the Herts cluster if we iron out pipeline-specific bugs.

## Next steps

* We are looking forward to testing if the new `dd-calibration` workflow can be used for LoTSS-HR, which would be a more efficient way to run the final imaging and self-calibration
* There is apparently an outstanding bug report on the use of SkyNet for generating sky models from VLASS. On the test field, we noticed that SkyNet produced a low-quality sky model based on the VLASS cutout, which severely affected the calibration quality. We would like to bring attention to this issue again and recommend using PyBDSF for the sky model generation instead.
* Continue testing LoTSS-HR processing on the Herts cluster and debugging any cluster-, field- or pipeline-specific issues.