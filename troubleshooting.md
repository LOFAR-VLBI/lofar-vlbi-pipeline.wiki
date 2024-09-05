# Overview
This page contains some of the most common errors you'll encounter during your pipeline runs.
If the problem you're facing isn't listed here you can check [LINC issue list](https://git.astron.nl/RD/LINC/-/issues) to see if a similar problem has been resolved.

* If you encounter the `Workflow cannot make any more progress` error that probably means your run was abruptly stopped eg. queue ran out of time.

## LINC errors

### Data

It is possible an error has occurred whilst downloading the data either for the target or calibrator. If this is the case, you may get an early error when running LINC indicating which SB is corrupt, e.g. `RuntimeError: Table name /your_workdirectory/L841680/L841680_SB020_uv.MS::SPECTRAL_WINDOW is invalid`. This can be checked by inspecting the MS directory. The best solution will be to download the faulty SB again.

### calibrator

* `[job losoto_clocktec] completed permanentFail`

In the log file of losoto_clocktec:

```bash
--> Starting 'CLOCKTEC' step (operation: CLOCKTEC).
2024-08-26 16:20:22 - DEBUG - No lofar.expion present, clock/tec separation maybe not optimal
2024-08-26 16:20:22 - INFO - Clock/TEC separation on soltab: phase000
2024-08-26 16:20:23 - DEBUG - 0 selected stations: []
2024-08-26 16:20:23 - DEBUG - Station indices: [False False False False False False False False False False False False
 False False False False False False False False False False False False
 False False False False False False False False False False False False
 False False False False False False False False False False False False
 False False False False False False False False False False False False
 False False False False False False False False] RS []
```

This can mean that the calibrator data is of poor quality. If it's possible try to download a different calibrator for your observations and run the pipeline again on that source. 

### target

* `[job dp3concat] completed permanentFail`

In concat_err.log:

```bash
std exception detected: RegularFileIO: error in open or create of file 
/your_workdirectory/tmp_file/tmpdir_LINC_target/L12345_SB_uv.dppp.MS/DATA_DESCRIPTION/table.dat: Too many open files
```
That means your cluster's open file limit is too low. Either try to raise it by `ulimit -Sn 30000` (if you have permission) or concat the files before the run. You can find the python script for concating files here: [jurjen93/lofar_helpers/ms_helpers/concat_with_dummies.py](https://github.com/jurjen93/lofar_helpers/blob/master/ms_helpers/concat_with_dummies.py). Run this script within the singularity image. After it creates concated .MS files you can run the target pipeline with those concated .MS files as your new data.
## LOFAR-VLBI errors