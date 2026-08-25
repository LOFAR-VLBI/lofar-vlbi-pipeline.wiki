Once you have run LINC Calibrator for the two calibrators data sets and selected the best one, it is time to run the next step of the processing: LINC Target.

This workflow ...

`flocs-run linc target $BASEDIR/$PROJECT/$EPOCH/$TARGET/Data/ --cal-solutions=/path/to/LINC_calibrator_L*/results_LINC_calibrator/cal_solutions.h5 --output-fullres-data --runner toil --scheduler slurm --slurm-time 24:00:00 --slurm-queue dine2,cosma8-ska --slurm-account do011 --do-smooth --rundir $SCRATCH_DIR/$PROJECT/$EPOCH`