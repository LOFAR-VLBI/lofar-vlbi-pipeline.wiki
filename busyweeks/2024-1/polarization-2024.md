## Group: Vijay Mahatma, (Reinout Van Weeren)

### Main aim: To be able to routinely detect linearly polarized sources with LOFAR at 0.3" resolution, and have it as a processing option in the LOFAR-VLBI pipeline

##Processing strategy for postage-stamp images (note parsets/scripts to do this for wide-field available -- Jurjen, Reinout)
1. Process through LINC
2. Process through ddf-pipeline
3. Run first few steps of Delay-Calibration pipeline to apply all previous solutions, and concatenate SBs to a single MS corrected for Dutch stations
4. Phaseshift MS to suitable delay calibrator and average
5. Process resulting MS through facetselfcal with fulljones soltype (see example commands below) until self-cal has converged.
6. Get merged*linearfulljones*.h5 parm from above.
7. Go back to original MS from step 3, phase-shift to target direction, apply beam corrections in the direction of delay calibrator, apply h5 parm from step 6, apply beam direction in direction of target (to undo previous beam correction), and average, to output a new MS with delay and fulljones corrections applied.
8. Process resulting MS through facetselfcal for 'residual' corrections (scalarphase and scalarcomplexgain; see below).
9. On final calibrated MS from step 8, run WSClean with fine-channel QU imaging.
10. Combine QU images for each channel into a QU cube.
11. Process QUcube through RMsynthesis to check for de-rotated polarization signal.


***
## Vijay

Results from Summer 2023 busy week indicated that leakage is still a big issue in processing bright 3C sources. We try to process these sources by running prefactor/LINC, and then the ddf-pipeline on pointings with a bright 3C source (which is suggested to suppress leakage and drive the polarization detections as shown for LoTSS DR2 products), and then finding fulljones corrections and applying them to the target direction, and then running RMsynthesis on that dataset. However this process still results in large leakage and not much of a hint of a polarization signal at Faraday Depths less than or greater than 0 rad/m^2. 

This busy week I tried a 'tweak' by applying a beam correction step in the DP3 step to apply delay-cal corrections, but this time applying beam corrections in the delay-cal direction before applying the fulljones corrections, and then 'un-doing' those beam corrections by then phase-shifting to the target direction and then applying beam corrections to the phase centre. This actually made image fidelity/RMS in the target direction worse, though it seems the amplitudes are higher, while still showing no sign of a real polarization detection in the Faraday depth spectrum. So, generally it is possible that the leakage levels are too high to 'correct', though this doesn't explain why LoTSS finds detections in the same 3C sources without the international stations. 

I also verified that the 'correct' solutions were being applied (the ddf DI corrections) in h5 format, and that the correct order of applying delay corrections is being used. 

Facetselfcal command to calibrate delaycal with fulljones:

`../../../pipeline/lofar_facet_selfcal/facetselfcal.py --imsize=1024 -i delaycal_L397957_facetselfcal_fulljones_noddf --pixelscale=0.075 --uvmin=40000 --robust=-1 --uvminim=0 --skymodelpointsource=1 --soltype-list="['scalarphasediff','scalarphase','scalarphase','scalarphase','scalarcomplexgain','fulljones']" --soltypecycles-list="[0,0,0,0,2,3]" --solint-list="['8min','32s','32s','2min','60min','20min']" --nchan-list="[1,1,1,1,1,1]" --smoothnessconstraint-list="[10.0,1.25,10.0,20.,7.5,5.0]" --normamps=False --smoothnessreffrequency-list="[120.,120.,120.,120,0.,0.]" --antennaconstraint-list="['core',None,None,None,None,None]" --forwidefield --avgfreqstep='97.656kHz' --avgtimestep='32s' --docircular --uvminscalarphasediff=0 --makeimage-ILTlowres-HBA --makeimage-fullpol --resetsols-list="[None,'alldutch','core',None,None,None]" --helperscriptspath=../../../pipeline/lofar_facet_selfcal/ --helperscriptspathh5merge=../../../pipeline/lofar_helpers/ --stop=15 L541947_concat_nophaseup_avgchan_avgtime.ms`

This is the resulting final image: 
<img width="519" alt="image" src="https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/77785349/f6f0033c-7ac9-4900-8f24-5aa93206d3a5">


This is the DP3 command to apply corrections to target 

`msin=L541949*.msdpppconcat msin.datacolumn=DATA msout=3C351_ep1_beamcor_delaycalfulljones_avg_noddf.ms msout.storagemanager=dysco msout.writefullresflag=False steps=[beam,ac,avg] #do beam correction, apply fj, average beam.type=applybeam beam.updateweights=True beam.direction=[] ac.type=applycal ac.parmdb=../Delay-Calibration_3C351_ep1_aoflag_no_tec_calpipeline_delaycal/facetselfcal/merged_selfcalcyle014_linearfulljones_L541947_concat_nophaseup_avgchan_avgtime.ms.copy.avg.h5 ac.correction=fulljones ac.soltab=[amplitude000,phase000] avg.type=averager avg.freqstep=2 avg.timestep=2`

This is the DP3 command with beam corrections in the delay-cal direction

`msin=L541949*.msdpppconcat msin.datacolumn=DATA msout=3C351_ep1_beamcor_delaycalfulljones_avg_noddf.ms msout.storagemanager=dysco msout.writefullresflag=False steps=[beam_cal,ac,beam_tgt,avg] #do beam correction, apply fj, average beam_cal.type=applybeam beam_cal.updateweights=True beam_cal.direction=[16h59m50.3999,60d07m14.404] ac.type=applycal ac.parmdb=../Delay- Calibration_3C351_ep1_aoflag_no_tec_calpipeline_delaycal/facetselfcal/merged_selfcalcyle014_linearfulljones_L541947_concat_nophaseup_avgchan_avgtime.ms.copy.avg.h5 ac.correction=fulljones ac.soltab=[amplitude000,phase000] beam_tgt.type=applybeam beam_tgt.updateweights=True beam_tgt.direction=[] avg.type=averager avg.freqstep=2 avg.timestep=2`


Facetselfcal command for target after applying delaycal fulljones corrections:

`../../../pipeline/lofar_facet_selfcal/facetselfcal.py -i 3C351_beamcor_fulljonesapply --skymodel=3C351.0.3.I.FITS.bbs --imsize=3200 --pixelscale=0.075 --robust=-1 --uvmin=20000 --soltype-list=['scalarphase','scalarphase','scalarcomplexgain'] --soltypecycles-list=[0,0,5] --solint-list=[5,1,30] --nchan-list=[1,1,1] --smoothnessconstraint-list=[20.0,5.0,10.0] --antennaconstraint-list=['alldutch',None,None] --forwidefield --stop=10 --multiscale --multiscale-start=2 --maskthreshold=[5] --helperscriptspath=../../../pipeline/lofar_facet_selfcal/ --helperscriptspathh5merge=../../../pipeline/lofar_helpers/ 3C351_ep1_beamcor_delaycalfulljones_avg_noddf.ms`

Facetselfcal command for target after applying delaycal fulljones corrections with delaycal beam correction:

`../../../pipeline/lofar_facet_selfcal/facetselfcal.py -i 3C351_delaybeamcor_fulljonesapply --skymodel=3C351.0.3.I.FITS.bbs --imsize=3200 --pixelscale=0.075 --uvmin=20000 --robust=-1 --uvminim=0 --soltype-list=['scalarphase','scalarphase','scalarphase','scalarcomplexgain'] --soltypecycles-list=[0,0,1,3] --solint-list=['5min','1min','1min','30min'] --nchan-list=[1,1,1,1] --smoothnessconstraint-list=[20.0,5.0,1.5,3.5] --antennaconstraint-list=['alldutch',None,None,None] --forwidefield --helperscriptspath=../../../pipeline/lofar_facet_selfcal/ --helperscriptspathh5merge=../../../pipeline/lofar_helpers/ --stop=10 --multiscale --multiscale-start=2 --maskthreshold=[5] 3C351_ep1_beamcor_delaycalfulljones_avg_noddf.ms`

<img width="513" alt="image" src="https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/77785349/66fca363-58bd-4a26-9892-d4b4dc34f2f1"> 
<img width="518" alt="image" src="https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/77785349/c4aa66af-11b6-43b1-9a50-07b4b14b3285">
The source 3C351, with delay-cal fulljones corrections applied. Top: With fulljones corrections applied. Bottom: The same, but with beam corrections of in the delay-cal direction applied before the fulljones corrections. Note I did further scalarphase self-cal corrections of the dataset with the top-hand image, and the data-set does not converge to the lower RMS of the same self-cal with the dataset with the bottom-hand image.



In either case, this is the resulting Faraday Depth spectrum. Pure leakage. This is the case with AND without applying ddf corrections, with and without fulljones corrections for the international stations:

<img width="367" alt="image" src="https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/77785349/f81e0278-7857-420d-b6b6-da1a5ae8fa8e">


Below is a promising source, that is polarized with LoTSS DR2 

<img width="293" alt="image" src="https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/77785349/2a9e31cb-2352-4ee2-ba9c-f177a07005fd">
<img width="371" alt="image" src="https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/77785349/b2620914-e4be-45f2-bcd5-afd3397222eb">



However the RM at a Faraday Depth of ~90 rad/m^2 is different to LoTSS, which is around 10 rad/m^2. This represents an issue as it's the same data...

Delay-cal processing for 3C34:
<img width="504" alt="image" src="https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/77785349/1cd7aedc-c75f-45ae-b46d-cbe0fe6d747e">


To do next time:
* Tweak calibration parameters for the above source
* Understand to what extend leakage is beam dependent
* Apply knowledge to other targets in LoTSS
* Get comparable plots to LoTSS processing by running RMsynthesis on ddf-pipeline QU cubes
