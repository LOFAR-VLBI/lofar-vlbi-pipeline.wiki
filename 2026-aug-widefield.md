# LoTSS subtraction
See https://github.com/LOFAR-VLBI/pilot/issues/159

The LoTSS subtraction had issues matching files with each other due to the ddf-pipeline being run on different data. The steps have been updated to
- fix the symlinks in SOLSDIR properly
- automatically rename the entries in SOLSDIR to match the MSes that are being processed in the delay calibration

Todo
- Not process frequency chunks that are not in the ddf-pipeline SOLSDIR (TBD depending on whether we really do want a LoTSS subtract, or just a 6" subtract at the end of dd-calibration)


# Test data set
We now have a 6 MHz test set for end-to-end testing.