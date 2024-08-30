# Sample overview:

Run wsclean with desired number of -channels-out
***

Generate input file for rmsynth1d. It’s an ASCII file with columns [freq_Hz, Q, U, Q_err, U_err] as space seperated. I’ve written the following script which I will put on my github
python make_rmsynth_datFile.py > 1_LINC_output-rmsynth-datFile.dat
Run rmsynt1d:
rmsynth1d -S 1_LINC_output-rmsynth-datFile.dat 
rmclean1d -S 1_LINC_output-rmsynth-datFile.dat
For rmsynth3d, we need to make image cubes from the individual FITS output of wsclean in step 1. I have written a scipt for it which I’ll put on github and post here as well. Once we have generated Stokes I, Q, U fits cubes, the rmsynth3d script also needs freq information for each slice. We can use rmtools_freqfile command to do this:
rmtools_freqfile 1_LINC_output-CUBE-Q-image.fits 1_LINC_output-freq.dat
Then to run rmsynth3d:
rmsynth3d 1_LINC_output-CUBE-Q-image.fits 1_LINC_output-CUBE-U-image.fits 1_LINC_output-freq.dat -i 1_LINC_output-CUBE-I-image.fits