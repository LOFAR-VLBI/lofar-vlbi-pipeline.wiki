

Aim of the week: Testing the new mode of the LINC pipeline (LINC-VLBI) 

We noted at the beginning of the week that the current flocs containers did not have the correct version of DP3 to run LINC-VLBI, so we ran it this week via the method stated here: https://linc.readthedocs.io/en/latest/running.html. We have let Frits know and he has now released an updated container.

* Lucy and Aleksandra have tested LINC-VLBI on 20 subbands of their own data.
Findings:
> Both Lucy and Aleksandra's tests failed due to 'Segmentation fault (core dumped)', on dp3_concat_5. We have investigated the segmentation error with Alex D. We tried running the same sources again, but with 10 subbands and --leave-tmpdir, but the error persisted. When running dp3concat outside of LINC, however, the error did not occur. Alex D ran Lucy's data on his machine and did not reproduce the error. Alex D and Aleksandra checked for memory usage, but found nothing to explain the error.

* Emanuele ran LINC-VLBI on 56 subbands of data. This run was successful, no SEGFAULT error but did not put the outputs in the specified directory, they remained in temporary directories (still under investigation).

* We have compared the outputs of LINC-VLBI to the old version of LINC. The differences are very small.

* Lucy has run LINC-VLBI solutions through phaseupconcat.cwl (part of the VLBI-pipeline) successfully.



Configurations, parameters and software versions:
- HBA_target_VLBI.cwl
- cwltool version 3.1.20240508115724
- linc_latest.sif (pulled from docker://astronrd/linc on 04/02/2025) container. 
- LINC version (cloned on 04/02/2025)

Example plots from successful runs (made using 56 subbands):
* ph_poldif_freq127049255
![ph_poldif_freq127049255 37109375](https://github.com/user-attachments/assets/e8297adc-8816-49ab-9a1e-e4df3d187c55)
* ph_polXX
![ph_polXX](https://github.com/user-attachments/assets/e882ba58-85c7-428d-b21a-99afbaf81bf5)


Tasks to be completed after busy week:
- Submit bug report on segmentation error, once we have a reproducible error to clearly share.

