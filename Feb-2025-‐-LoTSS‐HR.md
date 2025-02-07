**Group members: Leah Morabito, Roland Timmerman, Tim Shimwell, Neal Jackson**

As part of ongoing efforts towards the re-processing of LoTSS with the VLBI pipeline, one team was again dedicated to working on the LoTSS-HR pipeline this busy week. A variety of tasks were tackled this week, which we report on individually in the following sections

***

# Using scratch space in reprocessing

As I/O operations form a major bottleneck on various parts of the VLBI pipeline, significant improvements in computation time can be gained by running workflows on scratch storage (SSD) instead of the standard data storage (HDD). A test version of the `run_target.sh` script was prepared, directing the toil-cwl-runner parameters `--workDir`, `--tmpdir-prefix` and `--tmp-outdir-prefix` to the scratch directory. However, testing on spider encountered issues with the setup of scratch storage. More specifically, the spider compute nodes each have separated scratch storage pools which are unable to be read from other nodes. Removing the `--bypass-file-store` option appears to resolve this problem, though it is still unclear whether the overhead this creates is sufficiently offset by the benefit of using scratch.

Testing is currently ongoing on cosma as well, where we expect no further problems.

***

# De-bug cleanup steps

There were some issues with moving directories that needed to be merged in the case of the HBA_target workflow. This has been resolved by updating the slurm scripts to change where ddfpipeline solutions are kept. 

Still to do: checking the final cleanup for self-cal in light of what we might want to keep for catalogue generation. 

***

# Macaroons

Macaroons are tokens that can be used to authenticate for downloading data from the LTA. Authentication is needed even for data which is publicly available. The rclone data transfer protocol is very fast and stable, and uses macaroons for authentication. This is already set up for the sara LTA site, and is experimental for Juelich. It is possible to generate a macaroon for downloading a specific dataset. Macaroons are valid for only a short time, and should be generated programatically once the data is staged and ready to download. A function has been added to lbfield_utils.py to do this, which is then called by the do_download function. 

This is tested as far as checking that it works, but because Juelich is down this weekend rclone gives an error when trying to download using the maacaroon.

***

# Catalogue generation

We need to have a way to produce a final, main catalogue for LoTSS-HR (postage stamps). This will have to account for overlap between fields, and should be appended to as more fields are processed and become available. It requires:

* generating the information for each source using PyBDF
* collecting pointing information for each source (e.g., pointing name, distance from phase centre)
* checking for duplication between pointings (in the overlap)
* appending information to a main catalogue

We will start with scripts written by Martin/Tim as a basis, but these need to be updated for our specific postage-stamp case. 

Currently investigating what can be used from the final selfcal run by facetselfcal.py for the targets (will maybe need to adjust the cleanup step). 

***

# Further updates

## Automated processsing started
  * Azimuth (Matthijs)
  * Spider (Tim & Roland)

## LoTSS-HR and ILoTSS processing diverge
  * created a branch on lotss-hba-survey to start this. LoTSS-HR won't need/use ddfpipeline solutions as it will just be postage stamps
  * need to mark fields for LoTSS-HR and ILoTSS in database - two separate tables (Tim)
  * updating slurm files to use LINC VLBI instead of LINC target and other workflow updates (e.g., lotss-subtract -> process-ddf)


***
# Next steps / future work

* Produce first prototype of final catalogue
* Automatic processing of around 10 fields to start building first data release of LoTSS-HR
* Start processing for ILoTSS using data already at hand
* test incoproration of LINC-VLBI
* Confirm scratch version on cosma and benchmark scratch version on spider