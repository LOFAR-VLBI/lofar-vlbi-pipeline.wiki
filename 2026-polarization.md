Team: Vijay, Rishi, Jurjen

### Polarisation imaging
During this busy week, we have completed the polarisation imaging workflow and merged it to `master` in `pilot`. This was left from the [last busy week in February 2026](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/wiki/Feb2026--Polarization). This required reviewing, testing, and optimising the workflow, steps, and Python scripts.

### Leakage calibration
We have updated the automated generation of the delay-calibration configuration file for `facetselfcal` by adding a leakage calibration calibration step. This takes the `scalarcomplexgain` solution interval and smoothness constraints and uses this to perform a `complexgain` + `leakage` calibration for sources with a peak intensity below 1 Jy/beam and a `fulljones` for sources equal or larger than 1 Jy/beam.