**Group members: Leah Morabito, Roland Timmerman, Tim Shimwell, Neal Jackson**

In line with ongoing effort towards the re-processing of LoTSS with the VLBI pipeline, one team was again dedicated to working on the LoTSS-HR pipeline this busy week. A variety of tasks were tackled this week, which we report on individually in the following sections

***



* Using scratch space in reprocessing
* De-bug cleanup steps
  * This is done; problem with ddfpipeline solutions - solved in slurm files.
* Automated processsing started
  * Azimuth (Matthijs)
  * Spider (Tim)
* Macaroons
* Catalogue generation
* LoTSS-HR and ILoTSS processing diverge
  * created a branch on lotss-hba-survey to start this. LoTSS-HR won't need/use ddfpipeline solutions as it will just be postage stamps
  * need to mark fields for LoTSS-HR and ILoTSS in database - two separate tables (Tim)
  * updating slurm files to use LINC VLBI instead of LINC target