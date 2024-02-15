## Group: Vijay Mahatma, (Reinout Van Weeren)

### Main aim: To be able to routinely detect linearly polarized sources with LOFAR at 0.3" resolution, and have it as a processing option in the LOFAR-VLBI pipeline

***
## Vijay

Results from Summer 2023 busy week indicated that leakage is still a big issue in processing bright 3C sources. We try to process these sources by running prefactor/LINC, and then the ddf-pipeline on pointings with a bright 3C source (which is suggested to suppress leakage and drive the polarization detections as shown for LoTSS DR2 products), and then finding fulljones corrections and applying them to the target direction, and then running RMsynthesis on that dataset. However this process still results in large leakage and not much of a hint of a polarization signal at Faraday Depths less than or greater than 0 rad/m^2. 

This busy week I tried a 'tweak' by applying a beam correction step in the DP3 step to apply delay-cal corrections, but this time applying beam corrections in the delay-cal direction before applying the fulljones corrections, and then 'un-doing' those beam corrections by then phase-shifting to the target direction and then applying beam corrections to the phase centre. This actually made image fidelity/RMS in the target direction worse, though it seems the amplitudes are higher, while still showing no sign of a real polarization detection in the Faraday depth spectrum. So, generally it is possible that the leakage levels are too high to 'correct', though this doesn't explain why LoTSS finds detections in the same 3C sources without the international stations. 

I also verified that the 'correct' solutions were being applied (the ddf DI corrections) in h5 format, and that the correct order of applying delay corrections is being used. 

<img width="513" alt="image" src="https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/77785349/66fca363-58bd-4a26-9892-d4b4dc34f2f1"> 
<img width="518" alt="image" src="https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/77785349/c4aa66af-11b6-43b1-9a50-07b4b14b3285">

The source 3C351, with delay-cal fulljones corrections applied. Left: With fulljones corrections applied. Right: The same, but with beam corrections of in the delay-cal direction applied before the fulljones corrections. Note I did further scalarphase self-cal corrections of the dataset with the right-hand image, and the data-set does not converge to the lower RMS of the same self-cal with the dataset with the left-hand image.


