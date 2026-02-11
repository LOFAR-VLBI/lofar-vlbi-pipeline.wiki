# Overview
This page contains some of the most common errors you'll encounter during your pipeline runs.
If the problem you're facing isn't listed here you can check [LINC issue list](https://git.astron.nl/RD/LINC/-/issues) to see if a similar problem has been resolved.

* If you encounter the `Workflow cannot make any more progress` error that probably means your run was abruptly stopped eg. queue ran out of time.

### DP3 errors
In case of some clusters configured with eg. Network File System, you can get crashes on random MS files with DP3_err.log:
```
terminate called after throwing an instance of 'casacore::AipsError'
  what():  (/opt/lofar/casacore/src/casa/IO/LockFile.cc : 307) Failed AlwaysAssert tracePWRITE (itsLocker.fd(), (Char *)buffer, leng+infoLeng, SIZEREQID) == Int(leng+infoLeng)
```
This is a problem with how `casacore` library handles file locking and how file system implements it.

You can either create a `.casarc` file in your home directory with the line `table.nolocking: true`

or recompile `casacore` with additional flag `-DENABLE_TABLELOCKING=NO`, this means editing recipe file and building new singularity image if you are using flocs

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

* `[step structure_function] completed permanentFail`

In job_output_full.txt:

```bash
WARNING [job structure_function] exited with status:
ERROR [job structure_function] Job error:
("Error collecting output for parameter 'output_plot': ../../Software/LINC/steps/LoSoTo.Structure.cwl:60:7: Did not find output file with glob pattern: ['G38_hba_CNT_structure.png'])
WARNING[job structure_function] completed permanentFail
ERROR[step structure_function] Output is missing expected field file:Software/LINC/workflows/linc_target/finalize.cwl#finalize/structure_function/output_plot
ERROR[step structure_function] Output is missing expected field /Software/LINC/workflows/linc_target/finalize.cwl#finalize/structure_function/logfile
WARNING[step structure_function] completed permanentFail
```

To overcome this error disable structure_function step in while running the run_LINC_target_HBA script with an option
```bash
-e"--make_structure_plot=False"
```
or set 
```bash
"make_structure_plot": false
```
in your input JSON file.

### Running LINC with flocs-run 

If you run LINC with flocs-run you need the jshint tool installed on your cluster.

## LOFAR-VLBI errors