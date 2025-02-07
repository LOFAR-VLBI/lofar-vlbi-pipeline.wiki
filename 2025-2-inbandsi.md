## Goals

- Fit a spectrum from trusted surveys and/or NED within `plot_field.py` that can then be used later on within the pipeline.

## Accomplishments

- Optionally plotting spectra for every source within the delay calibrator table and saving fitting parameters within `delay_calibrators.csv`.
- Currently it will save parameters from trusted surveys, and if that's unavailable it will save parameters from NED, stating which one, the $$\chi^2$$ and number of photometry points.

### Early Example Plot: 

For The source: `--RA=193.747 --DEC=44.160`

From Trusted Surveys:
![spectrum_193 747_44 160](https://github.com/user-attachments/assets/8afa41ed-b29a-474e-a839-a979607bbf8b)

From NED:
![spectrum_193 747_44 160_NED](https://github.com/user-attachments/assets/77cd5228-a966-4ae8-a88d-c3fa8e66458f)

Delay Calibrator table (First and last 4 columns):

![Screenshot 2025-02-05 at 10 42 16](https://github.com/user-attachments/assets/e3e59cb3-c886-4125-9b6c-2ddcf7942262)

## Errors

With errors included, some example plots appear as:
![spectrum_193 185_54 381](https://github.com/user-attachments/assets/6f8e94cf-09e5-4a2b-add2-79eb42da438f)

## Implementation

- It is executable with the option --fit_spec in `plot_field.py`.
It runs as:
1. Fitting from trusted catalogues 
2. Check if $$\chi^2 > 20$$ and if it is, try to fit from NED. Also if Trusted cannot be fitted, for from NED.
3. Add results in to `delay_calibrators.csv`. 
- If Ned has been successful, use NED (since if NED has been used there is an issue with trusted catalogues).
- Otherwise add results from Trusted Catalogue fit.  

## To Dos:

- Include errors from all surveys trusted surveys.
- Look into some possible issues from attempting to use NED




