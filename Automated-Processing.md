## Group: Leah Morabito, Neal Jackson, James Petley, Frits Sweijen

### Main aim: To advance the automated post-processing of LoTSS at high res

---
### James 

I started by getting the latest version of [`monitor_lbcals.py`](https://github.com/LOFAR-VLBI/lotss-hba-survey/blob/4c306dd6d5ac49ca25df1335e0e035ecccc0b8ac/monitor_lbcals.py) running on the dataweb login of cosma. 

After some teething problems the system was working to the best of the LTA staging capabilities. 

I implemented the new `create_ms_list.py` syntax which looks something like `create_ms_list.py LINC calibrator <DATA_PATH>` and this seemed to work well. 

I also tested Martin's calibrator solutions checks which Leah had written a wraparound function for. This worked well and can go straight into the `monitor_lbfields.py` script.



