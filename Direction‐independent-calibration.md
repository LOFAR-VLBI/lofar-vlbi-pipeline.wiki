# `delay-calibration.cwl`

The workflow [`delay-calibration.cwl`](https://github.com/LOFAR-VLBI/pilot/blob/master/workflows/delay-calibration.cwl) performs direction-independent (DI) calibration. It takes raw (LTA) or pre-processed MeasurementSets (by LINC) and produces DI calibration solutions and fully concatenated DI calibrated datasets, ready for the direction-dependent calibration with the `dd-calibration.cwl` workflow.

The workflow applies LINC calibration solution + A-team flagging if LTA input is given, but will skip this if LINC-VLBI output is given. The workflow also (optionally) applies DDF direction-dependent corrections + LoTSS sky model subtraction for sources outside of the field, before phase-shifting the data to the delay calibrator and running self-calibration with [`lofar_facet_selfcal`](https://github.com/rvweeren/lofar_facet_selfcal). The DI solutions can (optionally) be applied to  the full data resolution MeasurementSets. An automated delay calibrator selection mode is also supported, in which multiple candidates are scored by phasediff scores and the best-performing one is selected.

>The phasediff score is based on the circular standard deviation on the solutions for RR-LL polarisation difference calibration. This is a good estimator for the calibration stability and therefore the S/N of a given calibrator source. See [de Jong et al. 2024](https://ui.adsabs.harvard.edu/abs/2024A%26A...689A..80D/abstract) for more details. This is used for both selection of calibrator sources as well as setting the calibration parameters.

Most parts of the strategy of this workflow are discussed by [Morabito et al. 2022](https://ui.adsabs.harvard.edu/abs/2022A%26A...658A...1M/abstract).

---

## Inputs

#### `msin`: Input MeasurementSets

An array of raw MeasurementSets, one per subband or frequency group, covering the target field. This can be both the 'raw' LTA data or the LINC-VLBI corrected data.

#### `solset`: LINC target pipeline solutions *(optional)*

An h5parm solution table produced by the LINC pipeline (with target and calibration solutions). When provided, these direction-independent solutions are applied to the MeasurementSet data and A-team sources are subtracted before further processing. If omitted, the setup and concatenate-flag stages are skipped. Hence, this depends which type of `msin` input is given (LTA or LINC output).

#### `delay_calibrator`: Delay calibrator catalogue *(optional)*

A CSV file identifying the delay calibrator source(s), with columns `Observation`, `Source_id`, `RA`, `DEC`, `Total_flux`, and `Peak_flux`. If not provided, the workflow runs `lofar-vlbi-plot` automatically to generate this catalogue from the data (requires internet access).

#### `image_catalogue`: Image catalogue 

An additional CSV catalogue used during the phaseup and calibrator selection stages.

#### `Ateam_skymodel`: A-team sky model

The sky model used for clipping bright A-team sources from the data during the setup stage.

#### `rfi_strategy`: AOFlagger RFI strategy

The AOFlagger strategy file applied during the concatenate-flag stage to flag radio frequency interference.

#### `filter_baselines`: Baseline filter string *(optional)*

A DP3 baseline filter expression applied during the preparation step.

#### `flag_baselines`: Baselines to flag *(optional)*

An explicit list of baseline patterns to flag with DP3, for example to exclude known bad stations.

#### `phasesol`: Phase solution table name *(optional)*

The name of the solution table to extract from the LINC `solset` for application to the target data.

#### `reference_stationSB`: Reference station subband *(optional)*

The subband index used as the reference when concatenating subbands in the concatenate-flag stage.

#### `number_cores`: Number of CPU cores *(optional)*

The number of cores made available to I/O- or memory-intensive steps.

#### `max_dp3_threads`: Threads per DP3 process *(optional)*

Controls the thread count for DP3.

#### `ddf_solsdir`: DDF-pipeline SOLSDIR directory *(optional)*

Path to the `SOLSDIR` directory of a DDF-pipeline run containing direction-dependent solutions for the Dutch stations. Required when applying DDF corrections or subtracting the LoTSS model. These corrections are used for the subtraction of the LoTSS model.

#### `ddf_rundir`: DDF-pipeline run directory *(optional)*

Path to the DDF-pipeline run directory containing model data needed for the LoTSS sky model subtraction. Required together with `ddf_solsdir`.

#### `box_size`: LoTSS subtraction box size in degrees *(optional)*

Defines the box region around the phase centre outside which the LoTSS model is subtracted from the data. Only used when `do_subtraction` is `true`.

#### `subtract_chunk_hours`: Time chunk size for LoTSS subtraction *(optional)*

The length in hours of each time chunk processed during LoTSS model prediction. Smaller values reduce peak memory usage at the cost of longer runtimes.

#### `do_subtraction`: Enable LoTSS model subtraction *(optional)*

When `true`, the LoTSS sky model is subtracted from the DDF-corrected data outside the box defined by `box_size`.

#### `model_image`: Initial delay calibration sky model image *(optional)*

A FITS image used to generate a starting sky model for the DI (self-)calibration.

#### `apply_delay_solutions`: Apply delay solutions to full MS *(optional)*

When `true`, the delay calibration solutions are applied back to the full concatenated MeasurementSets after calibration.

#### `do_validation`: Validate DI calibration solutions *(optional)*

When `true`, the merged output calibration solutions are assessed and a validation CSV is produced.

#### `rm_correction`: Rotation measure correction method *(optional)*

Selects the method used for ionospheric rotation measure corrections. Either `"RMextract"` or `"spinifex"`.

#### `select_best_n_delay_calibrators`: Number of delay calibrator candidates *(optional)*

When automatic delay calibrator selection is enabled, controls how many top-scoring candidates are calibrated before the best is chosen.

#### `starting_skymodel`: Starting sky model(s) for automatic selection *(optional)*

An array of FITS sky model files used to kick-start the delay calibration when `do_auto_delay_selection` is enabled. The number of models must equal `select_best_n_delay_calibrators`, and they must sort into the same order as the corresponding delay calibrator MSes.

#### `do_auto_delay_selection`: Automatically select the best delay calibrator *(optional)*

When `true`, multiple delay calibrator candidates are calibrated and scored by phasediff, and the best-performing one is automatically selected. Mutually exclusive with the standard `phaseup` path.

---

## Workflow Structure

```text
Setup (LINC solutions + A-team flagging)          [if solset provided]
  ↓
Sort, Concatenate & Flag                           [if solset provided]
  ↓
Process DDF (DD corrections + optional subtraction) [if ddf_rundir provided]
  ↓
  ├─ Phaseup & Self-Calibration                   [if do_auto_delay_selection = false]
  └─ Find Best Delay Calibrator                   [if do_auto_delay_selection = true]
       ↓
Validation                                         [if do_validation = true]
  ↓
Apply Delay Solutions to Full MS                   [if apply_delay_solutions = true]

```

---

## Step 1: Setup *(conditional)*

If a LINC `solset` is provided, this step applies the LINC direction-independent solutions to the raw target data, clips bright A-team sources using the provided sky model, and applies the rotation measure correction selected by `rm_correction`. This step is skipped entirely when no `solset` is supplied, which you need to do if you use LINC target output MeasurementSets where solutions are already applied.

## Step 2: Sort, Concatenate & Flag *(conditional)*

The pre-processed MeasurementSets are sorted by subband, concatenated in groups relative to the `reference_stationSB`, and flagged for RFI on the international baselines using AOFlagger with the provided `rfi_strategy`. This step runs only when the setup step produced output.

## Step 3: Process DDF *(conditional)*

If both `ddf_solsdir` and `ddf_rundir` are provided, the direction-dependent Dutch-station solutions from the DDF-pipeline are applied to the concatenated data. When `do_subtraction` is also enabled, the LoTSS sky model is predicted and subtracted from the data outside the region defined by `box_size`, processed in time chunks of `subtract_chunk_hours` to manage memory.

## Step 4a: Phaseup & Self-Calibration *(standard path)*

When `do_auto_delay_selection` is `false`, the data are phase-shifted to the single delay calibrator direction specified in the `delay_calibrator` CSV and self-calibrated using `lofar_facet_selfcal`. An optional `model_image` can be used to initialise the sky model. This step produces a calibrated per-calibrator MS, calibration solutions, and inspection plots.

## Step 4b: Find Best Delay Calibrator *(automatic selection path)*

When `do_auto_delay_selection` is `true`, the `find-best-delay-calibrator` sub-workflow is run instead. It phases up and self-calibrates the top `select_best_n_delay_calibrators` candidates, scores each by their phasediff, and selects the best-performing one. Optional `starting_skymodel` files can be supplied to kick-start each candidate's calibration loop.

## Step 5: Validation *(conditional)*

If `do_validation` is `true`, the merged calibration solutions from either the standard or automatic path are assessed and a validation CSV is produced, summarising the quality of the direction-independent calibration.

## Step 6: Apply Delay Solutions to Full MS *(conditional)*

When `apply_delay_solutions` is `true` and only a single delay calibrator was used (`select_best_n_delay_calibrators == 1`), the delay calibration solutions are applied back to every concatenated MS, producing corrected full-bandwidth datasets.

---

## Outputs

#### `msout`: Phase-shifted, calibrated delay calibrator MeasurementSets

An array of MeasurementSets phase-shifted to the delay calibrator candidates.

#### `msouts`: Full concatenated MeasurementSets *(optional)*

The full-bandwidth concatenated MeasurementSets after A-team clipping, optional DDF correction, and optional delay solution applied.

#### `solutions`: Delay calibration solutions

The calibration solutions produced by `lofar_facet_selfcal` in h5parm format. May be a single file or an array depending on whether automatic selection was used.

#### `validation_csv`: Calibration validation scores *(optional)*

A CSV file with quality metrics assessing the direction-independent calibration solutions. Only produced when `do_validation` is `true`.

#### `phasediff_score_csv`: Phasediff scores for calibrator candidates *(optional)*

A CSV file containing the phasediff scores computed for each delay calibrator candidate during automatic selection. Only present when `do_auto_delay_selection` is `true`.

#### `facetselfcal_config`: Self-calibration configuration file

The configuration file recording the settings passed to `lofar_facet_selfcal` during the delay calibration run.

#### `facetselfcal_starting_model`: Starting sky model(s)

The FITS sky model file(s) used to initialise the self-calibration loop, for provenance and reproducibility.

#### `pictures`: Inspection plots

Diagnostic plots generated by `lofar_facet_selfcal` during self-calibration, useful for manual quality assessment.

#### `logs`: Pipeline log directory

A directory containing the log files from all pipeline sub-stages, organised by sub-workflow.

#### `summary_files`: Pipeline summary statistics

JSON files produced by each major stage recording runtime statistics and processing metadata.