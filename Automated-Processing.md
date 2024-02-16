## Group: Leah Morabito, Neal Jackson, James Petley, Frits Sweijen

### Main aim: To advance the automated post-processing of LoTSS at high res

***
## James 

I started by getting the latest version of [`monitor_lbcals.py`](https://github.com/LOFAR-VLBI/lotss-hba-survey/blob/4c306dd6d5ac49ca25df1335e0e035ecccc0b8ac/monitor_lbcals.py) running on the dataweb login of cosma. 

After some teething problems the system was working to the best of the LTA staging capabilities. 

I implemented the new `create_ms_list.py` syntax which looks something like `create_ms_list.py LINC calibrator <DATA_PATH>` and this seemed to work well. 

I also tested Martin's calibrator solutions checks which Leah had written a wraparound function for. This worked well and can go straight into the `monitor_lbfields.py` script.

I have created several of the job submission scripts which can be found in the [`slurm` directory](https://github.com/LOFAR-VLBI/lotss-hba-survey/tree/master/slurm). They have been created to work with the new version of the `create_ms_list.py` script but will probably need some editing for specific inputs. The bookkeeping tasks are not yet defined and will decide where a lot of files and catalogues can be found. 

Current statistics:

![Screenshot from 2024-02-15 16-16-29](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/53266085/de626fea-a7f2-48e7-a513-7a1de32db557)


Hi, is there a conflict?

***




