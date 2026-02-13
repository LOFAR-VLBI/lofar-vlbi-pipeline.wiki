# Feature updates
## Automatic delay calibration selection
Users provide a list of delay calibrator candidates to the pipeline. These are sorted by a quality metric derived by comparing LBCS and the "phasediff score" and finding a reasonably well correlating parameter space <insert link to other busyweek>.

The pipeline has functionality automatically select the best candidate(s) based on the phasediff score by trying all of them, but could not yet validate the solutions. The pipeline will now validate the delay calibration solutions of all calibrators.