## Group members
* Emmy Escott
* Frits Sweijen
* Jurjen de Jong

## Goals of the group
* Develop automatic direction-dependent calibration workflow that takes the data after delay-calbration and returns a set of final solutions, without the need of human intervention. This follows from the [Busy Week February 2024](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/wiki/Automatic-direction-dependent-calibrator-selection)
* Make workflow for 1.2" imaging after the direction-dependent workflow
* Make workflow for post-processing (flux-scaling and astrometry)

## Results

### Automatic direction-dependent calibration
* We wrote a CWL workflow that wraps split-directions (to split out directions of potential calibrators) with calibrator selection 