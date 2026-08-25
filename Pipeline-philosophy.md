The pipeline is built in a modular way, where the desired outcome can be achieved by stringing the different modules together. The setup and running of LINC and PILOT modules can be accomplished using the [FLoCS runners](https://github.com/FLOCSoft/flocs-runners/) although the submission scripts may need cluster-specific adjustments. 

Below is a flowchart showing the different modules. These are described individually below with an overview of each module, and links to more detailed descriptions.

![lofar-vlbi-pipeline](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/7126374/1ec84fc4-e8bf-4ffd-b305-cb715a3fa89a)

__Module 0: Pipeline preparation__

Run the [plot_field.py](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/blob/master/plot_field.py) script using [instructions here](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/wiki/Plot-Field), which queries online databases for LoTSS and LBCS to construct catalogues of sources in the field, and provides an initial graphical representation. The catalogues that this step generates are input for PILOT to search for calibrators. It will also provide a short summary of the observation parameters, to help the user understand if the data is suitable for PILOT processing. *It is recommended to run this step before downloading the data to avoid wasting time and resources on an unsuitable dataset!*


__Module 1: LINC__

***Required** before any pipeline run.*

*Option 1:* Suitable LINC solutions exist for the target field, i.e. the international stations were included in the calibrator run. In this case, all you need is the final cal_solutions.h5 from the target run (which contains the calibrator solutions). Check that the solutions are good before proceeding. 

*Option 2:* Suitable calibrator / target solutions do not already exist. You need to run LINC for the calibrator and the target to generate the final cal_solutions.h5 from the target run (which contains the calibrator solutions). You should use the output_fullres_data setting in LINC target to return MeasurementSets at the full data resolution with LINC solutions and flagging applied. Do not change any of the other default settings for either the calibrator or target, but please do check that your solutions are good before proceeding.

__Module 1A: WIDE-FIELD MODE: ddf-pipeline__

***Required** if you are planning on doing widefield processing, otherwise optional.*

This is the direction-dependent processing for the Dutch array. Solutions from this are used to subtract sources outside the field of view of the international stations when performing wide-field high-resolution imaging.  If you are only processing "postage stamp" images of individual targets in the field, this step is not required.

__Module 2: PILOT: delay-calibration__

If output_fullres_data was not set to true for LINC target, this workflow applies all relevant solutions from the previous modules and performs A-team clipping. It then concatenates subbands into bands of 10 (2 MHz bandwidth) and performs aoflagging. For wide-field imaging (or optionally for postage-stamp imaging), you should use the do_subtraction option to subtract sources outside the 2.5x2.5 degrees field of view with the direction-dependent DDF solutions. After this, the delay-calibration is performed on a suitable in-field calibrator, which is selected automatically by PILOT or a manual catalogue can be provided (see [Morabito et al. 2022](https://arxiv.org/abs/2108.07283) and van der Wild et al. submitted to JOSS, for more details.) Self-calibration is done with [facetselfcal](https://github.com/rvweeren/lofar_facet_selfcal), with a complex decision tree based on experience and some parameters are generated using phasediff scores (see [de Jong et al. 2024](https://arxiv.org/pdf/2407.13247)) and by counting phase wraps. Finally, solutions are returned and can optionally be applied to the full datasets for the best calibrator.

__Module 3: PILOT: dd-calibration__

This module selects calibrator sources with high enough S/N from the given source_catalogue, based on the phasediff_score threshold, and splits out these directions into smaller datasets with a data resolution of 32 seconds and 390.72 kHz. These directions are then self-calibrated with [facetselfcal](https://github.com/rvweeren/lofar_facet_selfcal). The configuration files with self-calibration parameters are automatically determined, using the phasediff scores. The final solutions and calibration images are then validated and those that pass the validation are merged together in a multi-directional h5parm. The strategy and rational behind this approach are outlined in [de Jong et al. (2025)](https://arxiv.org/pdf/2508.12115). In the case of wide-field imaging: do not adjust the phasediff_score. In tne case of postage stamp imaging of target sources: it is recommend to put the phasediff_score at 6.0 (or higher) in case the target source is too low S/N for being a DD-calibrator according to wide-field imaging statistics.

__Module 4A: PILOT (WIDE-FIELD MODE): image_intermediate_resolution__

This module returns as a final product a wide-field image with a resolution of about 1.2 arcsecond. This resolution allows extra averaging of the UV data, which speeds up imaging by a factor 16 compared to 0.3 arcsecond imaging ([de Jong et al. 2024](https://arxiv.org/pdf/2407.13247); [Ye et al. 2025](https://ui.adsabs.harvard.edu/abs/2023arXiv230916560Y/abstract))

__Module 5A: PILOT (WIDE-FIELD MODE): facet_subtract__

This module splits out each facet in an individual dataset with calibration solutions applied, where each dataset is averaged based on the size of the facet. This helps speeding up the final imaging. The strategy and rational behind the current optimised approach is outlined in [de Jong et al. (2025)](https://arxiv.org/pdf/2508.12115).

__Module 6A: PILOT (WIDE-FIELD MODE): facet_imaging__

This model returns as a final product images of the individual facets and a wide-field mosaiced image with a sub-arcsecond resolution. The highest resolution with the current available LOFAR stations is 0.3 arcseconds ([Sweijen et al. 2022](https://ui.adsabs.harvard.edu/abs/2022NatAs...6..350S/abstract). To complement the intermediate resolution, it is also possible to go for a 0.6 arcsecond resolution, which speeds up the the imaging by a factor 2 compared to 0.3 arcsecond imaging.