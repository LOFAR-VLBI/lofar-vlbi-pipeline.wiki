# `facet-subtract.cwl`

The workflow [`facet-subtract.cwl`](https://github.com/LOFAR-VLBI/pilot/blob/master/workflows/facet_subtract.cwl) performs direction-dependent facet subtraction within PILOT. It uses MeasurementSets, direction-dependent calibration solutions, and 1.2" imaging output products to produce DD-corrected per-facet MeasurementSets ready for wide-field imaging. This was for the first time described by [Sweijen et al. 2022](https://ui.adsabs.harvard.edu/abs/2022NatAs...6..350S/abstract). The current implementation is discussed by [de Jong et al. 2025](https://ui.adsabs.harvard.edu/abs/2025MNRAS.542.3253D/abstract).

The workflow derives the facet layout from a merged h5parm, predicts model visibilities independently per facet polygon, constructs subtraction masks by summing contributions from all other polygons, and interpolates the result back at the original data resolution before subtraction. Calibration solutions and beam corrections are applied per facet before the final concatenation.

---

## Inputs

#### `msin`: MeasurementSets with target coverage

The primary input is the set of corrected MeasurementSets produced by `delay-calibration.cwl`.

#### `model_image_directory`: Directory of 1.2″ model images

A directory containing the model images at 1.2″ resolution produced by the `image_intermediate_resolution.cwl` workflow. These serve as the sky model from which visibilities are predicted for each facet.

#### `h5parm`: Merged multi-directional calibration solutions

A single multi-directional h5parm file containing calibration solutions for all directions, produced by the `dd-calibration.cwl` workflow. It is used both to derive the facet layout and to apply per-direction corrections during subtraction.

#### `tmpdir`: Temporary working directory *(optional)*

Path to a temporary directory for I/O-heavy intermediate files such as memory-mapped predict buffers. This saves compute time when running with `toil-cwl-runner` + SLURM on a cluster with a slow Shared disk (e.g. Spider).

#### `ncpu`: Number of CPU cores *(optional)*

Option to change the number of CPU cores for I/O-heavy jobs.

#### `dysco_bitrate`: Bits per float for visibility columns *(optional, default: 8)*

Sets the Dysco compression bit-rate applied to the output visibility columns during concatenation. Lower values give smaller files at the cost of some numerical precision. A discussion about optimal values can be found in [de Jong et al. 2025](https://ui.adsabs.harvard.edu/abs/2025MNRAS.542.3253D/abstract).

---

## Workflow Structure

```text
Make Facet Layout
  ↓
Gather Model Images
  ↓
Split Polygons
  ↓
Predict & Subtract Facets
  ↓
Concatenate Facets
```

---

## Step 1: Make Facet Layout

Using a MeasurementSet and the merged h5parm, this step derives the multi-facet region file that tiles the field of view. An image size of 22500 pixels is used internally to define the tessellation. The output is a single region file describing all facet boundaries.

## Step 2: Gather Model Images

The 1.2" image directory is filtered to retain only the model images relevant for prediction. This produces a cleaned directory passed to the predict step, avoiding issues with unrelated files in the model directory.

## Step 3: Split Polygons

The facet region file is split into individual polygon region files (one per calibrator or target direction) and a `polygon_info` CSV is generated. This CSV records the phase centre and averaging factors for each polygon, which are consumed downstream to correctly phase-shift and apply solutions per facet.

## Step 4: Predict & Subtract Facets

This is the core stage of the workflow, implemented as a sub-workflow scattered over all input MeasurementSets. For each MS, the workflow:

- **Averages** the data to a lower time and frequency resolution to reduce the cost of prediction.
- **Predicts** model visibilities for each facet polygon separately using the 1.2″ model images.
- **Constructs subtraction masks** by summing the predicted model components of all polygons *except* the one corresponding to each facet, isolating the contribution to be subtracted.
- **Upsamples** the predicted data back to the original time and frequency resolution.
- **Subtracts** the upsampled model from the original data column.
- **Phase-shifts** each facet MS to the facet centre, reading the phase centre and averaging factors from the `polygon_info` CSV.
- **Applies calibration solutions** from the corresponding calibrator direction in the h5parm.
- **Applies the beam** at the centre of the facet.

The output is one subtracted, phase-shifted MeasurementSet per facet per input MS.

## Step 5: Concatenate Facets

Each group of subband MeasurementSets per-facet is concatenated in time using DP3, producing one output MeasurementSet per facet.
---

## Outputs

#### `facet_ms`: Subtracted and concatenated per-facet MeasurementSets

An array of MeasurementSets, one per facet, having the direction-dependent solutions applied, sources outside of the facet subtracted, the beam applied, and ready for wide-field imaging.

#### `polygon_info`: Polygon metadata CSV

A CSV file recording the phase centre coordinates and averaging factors for each polygon, useful for provenance tracking and downstream processing.

#### `polygon_regions`: Individual facet region files

An array of region files (one per polygon) describing the boundaries of each facet, suitable for use in imaging or further processing steps.