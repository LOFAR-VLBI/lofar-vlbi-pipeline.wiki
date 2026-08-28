## LoTSS-HR DR2 updates

## Setting up LoTSS-HR processing on Herts

## Next steps

* We are looking forward to testing if the new `dd-calibration` workflow can be used for LoTSS-HR, which would be a more efficient way to run the final imaging and self-calibration
* There is apparently an outstanding bug report on the use of SkyNet for generating sky models from VLASS. On the test field, we noticed that SkyNet produced a low-quality sky model based on the VLASS cutout, which severely affected the calibration quality. We would like to bring attention to this issue again and recommend using PyBDSF for the sky model generation instead.