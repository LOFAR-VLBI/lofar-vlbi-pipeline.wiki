## 1. RM Tests
* OJ287 is known to be polarised in radio frequencies, particularly [in the MHz regime](https://academic.oup.com/mnras/article/527/1/672/7320322). To check for the polarised signal in LOFAR data, we want to look at the Faraday Dispersion Function after running RM synthesis. Real polarized emission should show up as a peak near the mean RM, which for OJ287, is [~30 rad/m^2](http://cutouts.cirada.ca/rmcutout/). Additionally, diagnostic plots like Q vs U can help identify and understand any potential leakages.

* For setting up RM-Tools and sanity check, running on small frequency range (120 MHz -> 126 MHz) split into 60 channels on output data of LINC pipeline. Details of scripts and commands in [Running RM Synthesis using RM-Tools](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/wiki/Polarization#running-rm-synthesis-using-rm-tools)


### Tests for OJ287, LINC output, small frequency range:

<img width="1297" alt="image" src="https://github.com/user-attachments/assets/abf3ed0a-1b7f-4be7-9728-b8514c95458f">
<img width="1297" alt="image" src="https://github.com/user-attachments/assets/4c235ea8-ffb0-4b62-9883-a09d86c3707a">
<img width="1297" alt="image" src="https://github.com/user-attachments/assets/62f20389-66c2-4c98-a388-e3aec695c498">

### Tests for another unpolarised source close to OJ287:
<img width="1297" alt="image" src="https://github.com/user-attachments/assets/c9ba4684-6929-4c38-884b-1e82a5ff02f0">
<img width="1297" alt="image" src="https://github.com/user-attachments/assets/4a432d58-7951-48e0-afe0-90f58aeb8ae8">
<img width="1297" alt="image" src="https://github.com/user-attachments/assets/84ccc287-bc9b-490b-89ea-ba472fabab4c">


## Running RM Synthesis using [RM-Tools](https://github.com/CIRADA-Tools/RM-Tools)

1. Run `wsclean` with the desired number of `-channels-out`.
```
Sample command:
wsclean -size 1000 1000 -scale 1.5arcsec -niter 10000 -weight briggs 0 -make-psf -name <output-prefix> -pol IQUV -channels-out 60 -data-column DATA FULLBAND_DATA/my_data*.ms
```

2. Generate input file for `rmsynth1d`:  
It’s an ASCII file with columns `[freq_Hz, Q, U, Q_err, U_err]` as space-separated. \
If you want stokes I included in the analysis, the ASCII file should beof the format `[freq_Hz, I, Q, U, I_err, Q_err, U_err]` \
To generate this file, I have written a script available [here](https://github.com/hrshe/phd-onboarding/blob/d9f6ae76d0b10584e20ffea10e2611d7a12620dd/make_rmsynth1d_datFile.py). This script extracts the Stokes I, Q and U values for given pixel for all the N channel output fits files from WSClean and stores it to an ASCII file to be given as an input to `rmsynth1d` or `rmclean1d`

```
python make_rmsynth1d_datFile.py [-h] [--source SOURCE] [-i] [--start START] n_images name_prefix x_pixel y_pixel

Extract data and errors from multiple FITS files and save to a file.

positional arguments:
  n_images         Number of images to process.
  name_prefix      Prefix for the FITS filenames.
  x_pixel          X pixel coordinate to extract.
  y_pixel          Y pixel coordinate to extract.

options:
  -h, --help       show this help message and exit
  --source SOURCE  Optional source name to be added as suffix to the output file.
  -i               Exclude Stokes I and I_err from the output file.
  --start START    Starting index for the files. Default is 0.

```

3. To run 1D RM Synthesis on this pixel:
```
rmsynth1d -S rmsynth1d_0000to00060_SourceName.dat
rmclean1d -S rmsynth1d_0000to00060_SourceName.dat
```

4. For `rmsynth3d`, we need to make image cubes from the individual FITS output of wsclean in step 1. I have written a [script](https://github.com/hrshe/phd-onboarding/blob/d9f6ae76d0b10584e20ffea10e2611d7a12620dd/make_fits_cube.py). 
```
python make_fits_cube.py [-h] [--suffixes [SUFFIXES ...]] n_images name_prefix

Combine multiple FITS files into a single FITS data cube.

positional arguments:
  n_images              Number of images to process.
  name_prefix           Prefix for the FITS filenames.

options:
  -h, --help            show this help message and exit
  --suffixes [SUFFIXES ...]
                        List of suffixes for different Stokes parameters. Default: '-I-image.fits -U-image.fits -Q-image.fits'


```

Once we have generated Stokes I, Q, U fits cubes, the rmsynth3d script also needs frequency information for each slice. We can use `rmtools_freqfile` command to do this:
```
rmtools_freqfile CUBE-Q-image.fits freq.dat
```

5. Then to run `rmsynth3d`:
```
rmsynth3d CUBE-Q-image.fits CUBE-U-image.fits freq.dat -i CUBE-I-image.fits
```

## 2. VLBI PolCal

3D RM synthesis plot (no RM-clean) of LINC data outputs for our field of interest. All sources in the field show evidence of polarised signal; this is clear evidence of polarisation leakage introducing false polarisation for the entire field. 

![image](https://github.com/user-attachments/assets/ca7447de-a049-4341-8672-1fd7cbb6c704)


3D RM synthesis plot (no RM-clean performed!) of the same field after a full-Jones calibration was performed on the ILT visibilities. Clearly, the field sources have disappeared, leaving only genuinely polarised sources left (in this case, OJ287). Note that calibration errors spread the signal (Stokes I and QUV) in the field, just as usual.

![image](https://github.com/user-attachments/assets/d0e1002f-c2ef-4ba7-83d1-2c83ef1884ce)

These diagnostics can be used with either Dutch stations only or the full ILT: since the signal (sky coherence matrix B) is overwhelmingly dominated by Stokes-I, unpolarised signal, a full-Jones calibration with a model including only Stokes-I will converge, though it will require careful validation to avoid bias! Always better to set up your observation in the standard way for polarisation (polarisation calibrator over multiple scans to solve for paralactic angle), BUT possible to recover large amounts of the signal and work from there, for sources with initial information. 
