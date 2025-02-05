Mid-week update (05/02/2025):

Aim of the week: Testing the new mode of the LINC pipeline (LINC-VLBI) 

We have noted that the current flocs containers do not have the correct version of DP3 to run the new LINC, so we are running it via the method stated here: https://linc.readthedocs.io/en/latest/running.html. We have let Frits know, who is working on an updated container.

So far Lucy, Aleksandra and Emanuele have tested LINC-VLBI on 20 subbands of their own data. Both Lucy and Aleksandra's tests failed due to 'Segmentation fault (core dumped)', on dp3_concat_5. Linked to this, other errors noticed in the logfiles:  [1;30mERROR[0m [31m[job dp3concat_5] Job error:
('Error collecting output for parameter \'flagged_fraction_dict\': ../../../../../../home2/lclews/Software/LINC/steps/dp3concat.cwl:189:9: Expression evaluation error:\n../../../../../../home2/lclews/Software/LINC/steps/dp3concat.cwl:189:9: Expecting value: line 1 column 1 (char 0)\.

Emanuele's test is still running, he is also part of the profiling group so is splitting their time.

We are currently investigating the segmentation error with Alex D. Both Lucy and Aleksandra are running LINC-VLBI again, but this time on 10 subbands and  with --leave-tmpdir, to isolate the problem. 

Configurations, parameters and software versions:
- HBA_target_VLBI.cwl
- cwltool version 3.1.20240508115724
- linc_latest.sif (pulled from docker://astronrd/linc on 04/02/2025) container. 
- LINC version (cloned on 04/02/2025)

Other tasks planned:
- Submit bug report on segmentation error, once we have a reproducible error to clearly share.
- compare LINC-VLBI solutions to original LINC target solutions.
