Based on previous user experience (thanks, Roland!) we came up with a decision tree which uses a combination of already available information and a couple of simple calibrations to assess a calibrator and come up with self-calibration parameters. This is a general overview:

* Complex source: if VLASS skymodel has more than one component, let phases converge first (scalarcomplexgain starts later and larger number of total iterations)
* Nearby bright sources: triggers phaseup of core to help suppress field
* Bright delay calibrator: add a bandpass calibration
* Solution intervals: calculated from an initial scalarphasediff
* frequency smoothing: calculated from an initial scalarphase



<img width="320" height="240" alt="image_009" src="https://github.com/user-attachments/assets/04db6df7-f492-4fe3-9b8e-787b4305e8cb" />

<img width="320" height="240" alt="image_014" src="https://github.com/user-attachments/assets/372c835b-c087-4f22-b577-d9fd193e17f5" />

<img width="320" height="240" alt="image_014" src="https://github.com/user-attachments/assets/3eecd399-d179-41be-9eeb-2c12acc14ac8" />


final settings: 

`imsize = 1600
pixelscale = 0.075000
robust = -1.500000
uvmin = 40000
maskthreshold = [7.000000]
soltype_list = ['scalarphasediff','scalarphase','scalarphase','scalarphase','scalarcomplexgain','scalarcomplexgain']
soltypecycles_list = [0,0,0,0,7,13]
solint_list = [4,1,1,4,'1h','9h']
nchan_list = [1,1,1,1,1,1]
smoothnessconstraint_list = [40.000000,1.200000,40.000000,40.000000,40.000000,0]
antennaconstraint_list = ['alldutch',None,None,None,None,None]
resetsols_list = [None,'alldutch','core',None,None,None]
docircular = True
forwidefield = True
stop = 15
paralleldeconvolution = 1024
parallelgridding = 6
channelsout = 12
fitspectralpol = 5
update_multiscale = True
skymodel = 'skymodel.txt'`


## CWL Implementation 

The overall changes to the pipeline are in a draft merge request on the gitlab repo - [here](https://git.astron.nl/RD/VLBI-cwl/-/merge_requests/112https://git.astron.nl/RD/VLBI-cwl/-/merge_requests/112) 

The main changes are the addition of the script described above and then the addition of some new CWL steps to the pipeline. The CWL steps are consolidated into a subworkflow in `./workflows/subworkflows/delay_cal_run.cwl`. This runs `skynet.py`, calculates phasediff score + scalarphase solve, generates custom config and finally runs `facetselfcal` with that config. 

The subworflow currently validates and also validates when added to the `phaseup-concat.cwl` workflow. However, during testing we are running into some errors in the `phaseup-concat.cwl` integration that will need to be ironed out in the coming weeks. 

### Next steps

* Finish testing running the subworkflow from the phaseup-concat workflow
* require the image catalogue???? continue thinking about this ... 
