**Group members: Leah Morabito, Roland Timmerman, Tim Shimwell, Neal Jackson**

In line with ongoing effort towards the re-processing of LoTSS with the VLBI pipeline, one team was again dedicated to working on the LoTSS-HR pipeline this busy week. A variety of tasks were tackled this week, which we report on individually in the following sections

***

# Using scratch space in reprocessing

As I/O operations form a major bottleneck on various parts of the VLBI pipeline, significant improvements in computation time can be gained by running workflows on scratch storage (SSD) instead of the standard data storage (HDD). A test version of the `run_target.sh` script was prepared, directing the toil-cwl-runner parameters `--workDir`, `--tmpdir-prefix` and `--tmp-outdir-prefix` to the scratch directory. However, testing on spider encountered issues with the setup of scratch storage. More specifically, the spider compute nodes each have separated scratch storage pools which are unable to be read from other nodes.

Testing of an initial scratch-version was therefore shifted back to cosma while a solution for spider is in development.

***

# De-bug cleanup steps
  * This is done; problem with ddfpipeline solutions - solved in slurm files.

***

# Macaroons

***

# Catalogue generation

***

# Further updates

## Automated processsing started
  * Azimuth (Matthijs)
  * Spider (Tim & Roland)

## LoTSS-HR and ILoTSS processing diverge
  * created a branch on lotss-hba-survey to start this. LoTSS-HR won't need/use ddfpipeline solutions as it will just be postage stamps
  * need to mark fields for LoTSS-HR and ILoTSS in database - two separate tables (Tim)
  * updating slurm files to use LINC VLBI instead of LINC target