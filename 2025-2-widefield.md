## Group members
* Emmy Escott
* Frits Sweijen
* Jurjen de Jong

## Goals of the group
* Develop automatic direction-dependent calibration workflow that takes the data after delay-calbration and returns a set of final solutions, without the need of human intervention. This follows from the [Busy Week February 2024](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/wiki/Automatic-direction-dependent-calibrator-selection).
* Make workflow for 1.2" imaging after the direction-dependent workflow
* Make workflow for post-processing (flux-scaling and astrometry)

## Results

### Automatic direction-dependent calibration
* We wrote a CWL workflow that wraps split-directions (to split out directions of potential calibrators) with calibrator selection and 2 calibration steps:
  1. 6" DDE-calibration in facet-mode with facetselfcal.
  2. 0.3" phase-up postage stamp calibration with facetselfcal with resetting (most of) the Dutch stations and automatically determined parameters, depending on their phasediff-score (see Section 3.3.1 from de Jong et al. (2024; https://arxiv.org/pdf/2407.13247)).
* Updated facetselfcal such that it can perform eary-stopping selection when self-calibration has converged. This depends on 3 criteria:
  1. Neural network score below <0.5, which means that the image has no or very minor artefacts.
  2. Solutions are stable, which means that the solutions haven't changed significantly compared to the previous cycle.
  3. Dynamic range and RMS have improved compared to the initial image.
* The final output of the workflow has merged the best solutions of the best calibrators into a final solution file, which is the input of the   1.2" imaging step.
* Alternatively, we are also adding a postage-stamp mode, that only runs the relevant calibration steps and skips the wide-field steps.