# Polarisation calibration and imaging

Team: Vijay, Hrishi, Jurjen

# Aims
For LOFAR, we want to be able to have polarization outputs: de-rotated linearly polarized intensity maps and RM maps of polarized science targets. This involves, generally, performing leakage calibration at the very least using an unpolarized calibrator, and applying it to the target direction, and then imaging the target in Stokes Q/U/V and performing RMSynthesis to de-rotate the signals to the RM of the science target.

### Polarisation imaging
During this busy week, we have completed the polarisation imaging workflow and merged it to `master` in `pilot`. This was left from the [last busy week in February 2026](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/wiki/Feb2026--Polarization). This required reviewing, testing, and optimising the workflow, steps, and Python scripts. Users are now able to use the polarization-imaging.cwl workflow to perform polarimetric mapping for any input MS, and generally it should be used after the data have been fully calibrated (see below). This workflow can also be used on the output MS from delay-calibration.cwl to perform RMSynthesis on the delay calibrator, as a diagnostic to confirm whether it is unpolarized or not. 

### Leakage calibration
We have updated the automated generation of the delay-calibration configuration file for `facetselfcal` by adding a leakage calibration calibration step. This takes the `scalarcomplexgain` solution interval and smoothness constraints and uses this to perform a `complexgain` + `leakage` calibration for sources with a peak intensity below 1 Jy/beam and a `fulljones` for sources equal or larger than 1 Jy/beam. Additionally, we have also updated the `scalarcomplexgain` (and therefore the leakage settings) from a default conservative 1hour solution interval and 40MHz smoothness constraints to:
```
    if peak_flux > 1:
        amplitude_solint = '20min'
        amplitude_smoothness = 5.0
    elif peak_flux > 0.5:
        amplitude_solint = '30min'
        amplitude_smoothness = 7.5
    else:
        amplitude_solint = '40min'
        amplitude_smoothness = 10.0
```
These settings are based on experience with brighter (higher S/N) calibrators.

### Delay-calibrator selection with polarisation information
To select a delay-calibrator for leakage calibration, we need to find a calibrator that is unpolarised. To do this, we have updated the plot_field script by adding information from the LoTSS RM Grid. The updated version now also:
1. Searches for polarized sources from the DR3 RMGrid catalog and pulsar catalog in the FoV and plots it.
2. Of these, looks for the polarized sources near delay cals in the field and adds basic information for these in the lbcs_catalogue.csv (default search radius around the delay cal: 0.3deg)

New arguments in the script are
```
  --rmgrid_catalogue RMGRID_CATALOGUE
                        input file for rmgrid_catalog [will be downloaded if does not exist]
  --pulsar_catalogue PULSAR_CATALOGUE
                        input file for pulsar_catalogue [will be downloaded if does not exist]
  --pol2delay_radius POL2DELAY_RADIUS
                        Radius around delay calibrators to select polarized sources. Examples: 0.3deg, 30arcmin
                        [default: 0.3deg]
```

Notes:
- Since DR3 RM grid not hosted online yet, by default retrieves the DR2 RM grid catalog from https://lofar-mksp.org/wp-content/uploads/2022/08/LoTSS_DR2_RMGrid_v1_RMTable.fits_.gz
- DR3 RM grid can be provided by:
`--rmgrid_catalogue RMGRID_CATALOGUE`
This overrides DR2 catalog download
- pulsar catalog not online, can be provided by:
`--pulsar_catalogue PULSAR_CATALOGUE`
Pulsars ignored if catalog not provided
- Util added to handle different column names in different catalogs

More information/examples on ticket:https://github.com/LOFAR-VLBI/pilot/issues/166

Example:
`python3 plot_field.py  --RA 0.37 --DEC 24.25 ../DR3_RMGrid_v2.fits --pulsar_catalogue ../DR3_pulsars_known_v2.fits`
With printed output:
```
Attempting to find or download LBCS catalogue.
DOWNLOADING LBCS Skymodel for the target field
Attempting to find or download LoTSS catalogue.
DOWNLOADING LOTSS Skymodel for the target field
Radius is 1.5
Finding bright sources outside field
DOWNLOADING LOTSS Skymodel for the target field
Radius is 5.0
All LBCS sources are unique
No duplicate sources found
['989996894----', '969995999----', '999698944----', '200-10000----']
Writing delay calibrator candidate file ./delay_calibrators.csv
There are 4 delay calibrators within 1.24 degrees of the pointing centre
There are 111.0 sources above 10.0 mJy within 1.24 degrees of the phase centre.
Querying GAIA quasars for ./image_catalogue.csv
Found 7 quasar cross-matches
Querying GAIA quasars for ./delay_calibrators.csv
Found 1 quasar cross-matches
Using user-supplied RM-grid catalogue: ../DR3_RMGrid_v2.fits
Found 2 LoTSS polarized 1.24 deg (74.4 arcmin) of RA=0.370000, DEC=24.250000
Found 0 pulsars 1.24 deg (74.4 arcmin) of RA=0.370000, DEC=24.250000
Assumed averaging - nchannels: 16; time averaging: 1.0
```

<img width="600" height="600" alt="Image" src="https://github.com/user-attachments/assets/562542ad-689b-4e08-840b-e3c39c102eb8" />


<img width="600" height="120" alt="Image" src="https://github.com/user-attachments/assets/a27467b6-8d97-4155-83dd-70ac9ecc7545" />

Example with pulsar present in the field:

<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/68b2b137-6dbd-437e-bc27-4103c3abc863" />


### Next steps
* Test the leakage calibration configuration file updates on different delay calibrators
* Wait for the RM Grid DR3 to be uploaded, so we can automatically download it in `plot_field` for cross-matching
* Test and update the selection criteria for the delay-calibrator with polarisation information (max allowable distance to delay-calibrator etc.)
* Test, in an end-to-end sense, the entire set of workflows to produce polarization data products: 1. linc-calibrator, linc-target, delay-calibration, dd-calibration, polarization-imaging (and other variants of running things in between, e.g. facet-imaging, facet-subtract etc).