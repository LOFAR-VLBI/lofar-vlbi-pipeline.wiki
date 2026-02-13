# Profiling

Group members: Jonny, Gabriella, Marcin, Sagar (+Frits)

Our main goal for this Busy Week was to profile the computational requirements of the various different components of the LINC and Pilot pipelines, with a side goal of testing the running of the pipelines and debugging any issues. We ran LINC Calibrator, LINC Target and Pilot (VLBI) Delay Calibration using a variety of computing resources (e.g. single-node, multi-node runs). We have been adding our results to [profiling-results](profiling-results) as we collect the relevant information for our runs.

All of us have been using Frits' FLoCs runners (https://github.com/FLOCSoft/flocs-runners) to run the pipelines with Toil, with the --record-toil-stats option added to ensure that the relevant job information is kept to allow the profiling stats to be produced (some examples of the commands run are included below). 

## LINC Calibrator


## LINC Target


## Pilot (VLBI) Delay Calibration