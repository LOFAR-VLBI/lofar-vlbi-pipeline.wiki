**Group members: Jonny Pierce, Gabriella Di Gennaro, Marcin Hajduk, Sagar Sethi (+ Frits Sweijen)**

Our main goal for this Busy Week was to profile the computational requirements of the various different components of the LINC and Pilot pipelines, with a side goal of testing the running of the pipelines and debugging any issues. We ran LINC Calibrator, LINC Target and Pilot (VLBI) Delay Calibration using a variety of computing resources (e.g. single-node, multi-node runs). We have been adding our results to [profiling-results](profiling-results) as we collect the relevant information for our runs.

All of us have been using Frits' FLoCs runners (https://github.com/FLOCSoft/flocs-runners) to run the pipelines with Toil, with the --record-toil-stats option added to ensure that the relevant job information is kept to allow the profiling stats to be produced (some examples of the commands run are included below). The stats plots and summaries were obtained using the instructions and scripts at https://github.com/LOFAR-VLBI/profiling.

## LINC Calibrator

### Standard LINC calibrator run - 40 subbands, one node on tryton plus computer in Centre of Informatics Tricity Academic Supercomputer and networK (Marcin)

Command run:
`flocs-run linc calibrator --runner toil --record-toil-stats --slurm-account hajduk --mspath /users/scratch1/hajduk/Data/LC20_037/Run2/Std2/`

Output of `plot_toil_heatmap.py`:

<p align="center">
<img width="600" height="450" alt="cpu_vs_ram_heatmap_stat" src="https://github.com/user-attachments/assets/709378d3-c712-4cdd-badc-87a1f25deb3d" />
</p>

Output of `parse_toil_stats.py`:
[stats_summary.txt](https://github.com/user-attachments/files/25290186/stats_summary.txt)

Output of `proc_toil_stats.py`:
[stats_proc.txt](https://github.com/user-attachments/files/25290206/stats_proc.txt)

## LINC Target

### Run with ddf (Gabriella, no stats recorded)

Command run:
`flocs-run linc target /target/Data/ /calibrators/3C196/Pre-Facet-Calibrator/results/cal_values/cal_solutions.h5 --rundir=/target --runner=toil --scheduler singleMachine --selfcal --selfcal-strategy=HBA --output-fullres-data`

Pre-DDF run (preferably, not in the same folder as the LINC target, to avoid to overwrite MSes):

    MSs = sorted(glob.glob("target/LINC_target_*/results_LINC_target/results/*pre-cal.ms"))
    for ms in MSs:
      os.system("DP3 msin="+ms+" msout="+ms.split("results/")[1]+" msout.storagemanager=dysco msout.uvwcompression=false msout.antennacompression=False steps=[]")

DDF run (necessary to subtract the model in the delay calibration; inside `flocs`, about 3 days run): 
`pipeline.py config.cfg`

[config.cfg](https://github.com/user-attachments/files/25482874/config.txt)
[big-mslist.txt](https://github.com/user-attachments/files/25482880/big-mslist.txt)
[mslist.txt](https://github.com/user-attachments/files/25482881/mslist.txt)

## Pilot (VLBI) Delay Calibration

Note that both the below runs encountered issues at the validation stage, but were considered as essentially finished.

### Simple delay calibration run - no subtract, full dataset, multiple 64-core nodes on LOFAR-UK cluster (Jonny)

Command run:
`flocs-run vlbi delay-calibration --runner toil --scheduler slurm --slurm-time 24:00:00 --slurm-queue core64 --slurm-account car --record-toil-stats --ms_suffix dp3concat --delay-calibrator delay_calibrators.csv LINC_target_L662484_2026_02_08-03_03_36/results_LINC_target/results`

Output of `plot_toil_heatmap.py`:

<p align="center">
<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/5e872ae5-f607-464f-9377-3d81f0bc12f5" />
</p>

Output of `parse_toil_stats.py`:
[stats_summary-VLBI_delay_calibration-no_subtract.txt](https://github.com/user-attachments/files/25292799/stats_summary-VLBI_delay_calibration-no_subtract.txt)

Output of `proc_toil_stats.py`:
[stats-VLBI_delay_calibration-no_subtract.txt](https://github.com/user-attachments/files/25266540/stats-VLBI_delay_calibration-no_subtract.txt)

### Delay calibration run including source subtraction outside box of 1.5 deg; full dataset, on local machine in Bologna with 128 CPU and 500 GB RAM (Gabriella)

* Targeted observations (not using LoTSS pointings)
* `plot_field.py --continue_no_lotss` ran outside of the pipeline
* in-field calibrator chosen by the user (not automatically with the pipeline)

Command run: `flocs-run vlbi delay-calibration LINC_target_L762475_2025_11_28-22_39_23/results_LINC_target/results --ms-suffix dp3concat --delay-calibrator=delay_calibrators.csv --runner=toil --scheduler singleMachine --record-toil-stats --image-catalogue=lotss_catalogue.csv --ddf-solsdir=./DDF/SOLSDIR/ --ddf-rundir=./DDF/ --do-subtraction --box-size=1.5 --subtract-chunk-hours=0.3 --max-dp3-threads=32 --rundir ./`

Output of `plot_toil_heatmap.py`: 

<p align="center">
<img width="600" height="600" alt="cpu_vs_ram_heatmap_stat" src="https://github.com/user-attachments/assets/19a6e91f-e88c-484b-a615-0a841150bf84" />
</p>

Output of `proc_toil_stats.py`: [stats_delaycalibration_withsubtraction.txt](https://github.com/user-attachments/files/25290998/stats_delaycalibration_withsubtraction.txt)

### Next steps:
* Continue to conduct trial runs of the various pipelines and processes involved in LOFAR-VLBI data processing including DD calibration (Gabriella)
* Add collected profiling stats to [profiling-results](profiling-results) as we go

