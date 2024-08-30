## Reference Commands

1. **Run `wsclean`** with the desired number of `-channels-out`.

2. **Generate input file for `rmsynth1d`**:  
   It’s an ASCII file with columns `[freq_Hz, Q, U, Q_err, U_err]` as space-separated. \
   If you want stokes I included in the analysis, the ASCII file should beof the format `[freq_Hz, I, Q, U, I_err, Q_err, U_err]` \
   To generate this file, I have written a script available [here](https://github.com/hrshe/phd-onboarding/blob/d9f6ae76d0b10584e20ffea10e2611d7a12620dd/make_rmsynth1d_datFile.py)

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