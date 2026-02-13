# Feature updates
## Automatic delay calibration selection
**Relevant ticket(s):** [PILOT|I90](https://github.com/LOFAR-VLBI/pilot/pull/90)

**Relevant PR(s):** [PILOT|PR90](https://github.com/LOFAR-VLBI/pilot/pull/90)

Users provide a list of delay calibrator candidates to the pipeline. These are sorted by a quality metric derived by comparing LBCS and the "phasediff score" and finding a reasonably well correlating parameter space <insert link to other busyweek>.

The pipeline has functionality automatically select the best candidate(s) based on the phasediff score by trying all of them, but could not yet validate the solutions. The pipeline will now validate the delay calibration solutions of all of the best calibrator candidates that are requested.

## Delay calibration validation
**Relevant issue(s)**: [PILOT|I92](https://github.com/LOFAR-VLBI/pilot/issues/92)

**Relevant PR(s)**: [PILOT|PR93](https://github.com/LOFAR-VLBI/pilot/pull/93)

The Pipeline can validate calibration solutions <insert link to other busyweek>, but failed in scenarios that looked acceptable to the eye.