# Selecting a field

Below are some guidelines for selecting a field, before beginning any data processing. As datasets containing international stations are quite large, it is best to check that the data is suitable before downloading everything.  In the [Pipeline philosophy](Pipeline-philosophy) you can see that **Module 0: Pipeline Preparation** sits at the beginning.  This is a stand-alone python script that you can run using either the pointing centre RA, Dec (if known) or a single measurement set from your target pointing. It will check many of the items from the list of considerations below, although it cannot check data quality.

**You should run the preparation step (plot_field.py) before downloading your entire dataset.**  Instructions can be found [here](Plot-Field). 

## Considerations for International station processing:

* **Ionosphere**:
  Should not be particularly bad, in particular for calibrating the international LOFAR stations. 
  Check inspection plots from LINC. [Here](https://tikk3r.github.io/flocs/docs/hall-of-dangers.html) are some examples of calibration solutions that are considered to be "bad".
  If it’s been processed successfully by the Surveys Key Science Project (KSP) infrastructure, it should be okay.
* **Field of View**:
  The Surveys standard averaging is 16 channels/subband and 1 sec, which limits the Field of View (FoV) to ~1.25° from the centre.
  Your target and LBCS calibrators should be inside this.
* **Distance between in-field calibrator and target**:
  An acceptable value will vary based on ionosphere and the distribution of sources in the field.
  As a rule of thumb, 1° separation should be okay, but it is safer to look for a calibrator within 0.5°.
  The pipeline will pick the best in-field calibrator if there are multiple choices, but you can always manually phase reference a calibrator closer to your target from a more distant calibrator. For wide-field imaging, the phase centre of the observation is your "target".
* **Flux Density**:
  In principle the limiting RMS noise will be ~35 μJy/beam for an 8 hour observation imaged at 0.3".
  In practice, the quality of your image / amount you have to self-calibrate will depend on all of the factors above, including the distance from the phase centre of the observation.
* **Source structure**: Keep in mind that not all point sources at 6” resolution are point sources at 0.3” resolution.
  If you expect your 1 mJy/beam source to break equally into 4 components, each component will only be 250 μJy/beam and therefore only a 2.5σ detection for 100 μJy/beam RMS.
* **Flux calibrator**:
  High resolution models of 3C295 and 3C196 have been included in [LINC](https://git.astron.nl/RD/LINC).
* **Bandwidth**: The high-band antennas (HBA) have a strong bandpass roll-off at their lower frequency end.
  We recommend using the standard Surveys frequency range of 120–168 MHz.
  NOTE: the Surveys setup places some individual subbands above 168 MHz, but the RFI in this frequency range is incredibly strong and virtually all data above 168 MHz will be impacted.
  We recommend discarding subbands above 168 MHz.

As an example, a good field will have: the target within ~ 1° from the pointing centre, an LBCS calibrator < 0.5 degrees from your target, no bright (> 1 Jy) sources within ~ 1°, reasonable to good ionospheric conditions, with 16 channels/subband and 1 second time resolution.
If your data is averaged more than this, you may run into problems.
