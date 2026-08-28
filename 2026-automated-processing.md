## LoTSS-HR DR2 updates

In preparation for LoTSS-HR DR2, there are several improvements and bug-fixes which we aim to implement before running DR2 processing at scale:

**Improvements:**

* We want to switch to using FLoCs runners to reduce the amount of custom logic in `autoPILOT` and automatically benefit from updates.
* We re-organized the repository to ease future maintenance
* We updated to the latest version of `PILOT` to improve the quality of the automatic DI calibration
* We need to revise the self-calibration of the targeted sources to be more efficient with core hours
* We incorporated the cataloguing in the fully automated processing
* We are looking at improving the strategy used for the DD-calibration, to also include peeling of bright nearby sources, which are particularly problematic for postage-stamp imaging like in LoTSS-HR

**Bug fixes:**

* There was something...

## Setting up LoTSS-HR processing on Herts

## Next steps

* We are looking forward to testing if the new `dd-calibration` workflow can be used for LoTSS-HR, which would be a more efficient way to run the final imaging and self-calibration
* There is apparently an outstanding bug report on the use of SkyNet for generating sky models from VLASS. On the test field, we noticed that SkyNet produced a low-quality sky model based on the VLASS cutout, which severely affected the calibration quality. We would like to bring attention to this issue again and recommend using PyBDSF for the sky model generation instead.