# Selecting a field

Before beginning any data processing, it is important to keep several things in mind.
First, the pipeline assumes that you are giving it something sensible, and it does not (yet) make any quality checks.
That means if you give it data which it cannot handle, you will not get quality results.
Before you select a field, or begin any data processing, please follow these guidelines:

* **Ionosphere**:
  should not be particularly bad. 
  Check inspection plots from the observatory.
  If it’s been processed successfully by the Surveys Key Science Project (KSP) infrastructure, it should be okay.
* **Field of View**:
  The Surveys standard averaging is 16 channels/subband and 1 sec, which limits the Field of View (FoV) to ~1.25° from the centre.
  Your target and LBCS calibrators should be inside this.
* **Distance between calibrator and target**:
  An acceptable value will vary based on ionosphere and the distribution of sources in the field.
  As a rule of thumb, 1° separation should be okay, but it is safer to look for a calibrator within 0.5°.
  The pipeline will pick the best in-field calibrator if there are multiple choices, but you can always manually phase reference a calibrator closer to your target from a more distant calibrator.
* **Flux Density**:
  In principle the limiting RMS noise will be ~100 μJy/beam for an 8 hour observation.
  In practice, the quality of your image / amount you have to self-calibrate will depend on all of the factors above, including the distance from the phase centre of the observation.
* **Source structure**: Keep in mind that not all point sources at 6” resolution are point sources at 0.3” resolution.
  If you expect your 1 mJy/beam source to break equally into 4 components, each component will only be 250 μJy/beam and therefore only a 2.5σ detection for 100 μJy/beam RMS.
* **Flux calibrator**:
  High resolution models of 3C295 and 3C196 have only been included in [LINC](https://git.astron.nl/RD/LINC) relatively recently.
  If you are using the latest version of prefactor you should be fine.
  If you haven’t pulled this repository in a while, we recommend you do so.
* **Bandwidth**: The high-band antennas (HBA) have a strong bandpass roll-off at their lower frequency end.
  We recommend using the standard Surveys frequency range of 120–168 MHz.
  NOTE: the Surveys setup places some individual subbands above 168 MHz, but the RFI in this frequency range is incredibly strong and virtually all data above 168 MHz will be impacted.
  We recommend discarding subbands above 168 MHz.

As an example, a good field will have: the target within ~ 1° from the pointing centre, an LBCS calibrator < 0.5 degrees from your target, no bright (> 1 Jy) sources within ~ 1°, reasonable to good ionospheric conditions, with 16 channels/subband and 1 second time resolution.
If your data is averaged more than this, you may run into problems.

# Helpful information and links

The [LOFAR-VLBI](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline) pipeline, while self-contained, works within a larger framework of LOFAR data processing.
As the LOFAR software installation and maintenance can be quite complex, we also strongly recommend the use of [Apptainer](https://apptainer.org/) (also known as Singularity) for your data processing.
Before you begin, please take some time to familiarise yourself with the following:

* **Singularity** is the way we containerize the LOFAR software.
  That means all the LOFAR software you need is included in one Singularity "image" which you invoke to run the pipeline.
  You do not need to build your own image, but it is useful to understand how Singularity works: see the Singularity [documentation](https://apptainer.org/documentation/) for more details.
* **LINC** is used for direction-independent calibration of the Dutch stations, prior to running the LOFAR-VLBI pipeline.
  It is useful to familiarise yourself with [LINC](https://git.astron.nl/RD/LINC) before using it.
  The LINC [documentation](https://linc.readthedocs.io/en/latest/) are helpful places to start.

The LOFAR-VLBI pipeline makes use of two catalogue servers.
It is a good idea to check whether or not there is coverage of your field beforehand:

* **LBCS**:
  The [Long Baseline Calibrator Survey (LBCS)](https://github.com/nealjackson/lbcs) is now complete, and provides information on LOFAR-VLBI in-field calibrators across the sky.
  You should check that there is coverage for your field before you process your data.
  The catalogue can be queried through the [LBCS catalogue server](https://lofar-surveys.org/lbcs.html).

* **LoTSS**:
  Useful information is collected from the LOFAR Two-metre Sky Survey (LoTSS) on the sources in your field.
  If LoTSS does not cover your field, you will have to manually produce a catalogue at 6” resolution using the Dutch array before you run the LOFAR-VLBI pipeline.
  The catalogue can be queried through the [LoTSS catalogue server](https://vo.astron.nl/lofartier1/lofartier1.xml/cone/form).

Additionally, the LOFAR-VLBI pipeline uses the self-calibration script [facetselfcal](https://github.com/rvweeren/lofar_facet_selfcal) ([Van Weeren et al. (2021)](https://ui.adsabs.harvard.edu/abs/2021A&A...651A.115V/abstract)), which in turn requires some functionality from [lofar_helpers](https://github.com/jurjen93/lofar_helpers) (developed by Jurjen de Jong).