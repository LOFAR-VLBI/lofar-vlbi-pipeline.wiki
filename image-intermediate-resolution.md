# `image_intermediate_resolution.cwl`

The workflow [`image_intermediate_resolution.cwl`](https://github.com/LOFAR-VLBI/pilot/blob/master/workflows/image_intermediate_resolution.cwl) produces an intermediate 1.2" resolution wide-field image with direction-dependent calibration solutions and DI-calibrated MeasurementSets. The workflow follows on the `dd-calibration.cwl` workflow and generates a 1.2″ tapered images suitable for science and as input for the `facet_subtract.cwl` workflow.

The workflow averages the input data to a lower resolution, optionally derives a facet layout, runs WSClean with direction-dependent solution application across all facets, and validates the resulting image.

1.2" imaging is in more detail discussed by [Ye et al. 2025](https://ui.adsabs.harvard.edu/abs/2023arXiv230916560Y/abstract) and [de Jong et al. 2024](https://arxiv.org/pdf/2407.13247).

---

## Inputs

#### `msin`: MeasurementSets to image

An array of MeasurementSets that will be jointly imaged coming from the `delay-calibration.cwl` workflow.

#### `dd_solutions`: Direction-dependent calibration solutions

A multi-directional h5parm containing amplitude and phase solutions for all facet directions from the `dd-calibration.cwl` workflow. These are applied per-facet during imaging by WSClean.

#### `image_size`: Image dimensions in pixels *(optional)*

The size of the output image in pixels. The facet layout step uses a value 10% larger than this internally to ensure full coverage of the image edges, which prevents deconvolution issues near the edge of the field.

#### `pixel_scale`: Pixel size in arcseconds *(optional)*

Sets the angular size of each pixel in the output image. At the default of 0.4″ per pixel, a 22500-pixel image covers roughly 2.5° on a side.

#### `facet_region_file`: User-provided facet layout *(optional)*

A DS9 region file describing the facet tessellation. If provided, the automatic facet layout derivation step is skipped and this file is used directly. This is useful when a consistent facet layout is required across multiple runs.

#### `number_cores`: Number of CPU cores *(optional)*

The minimum number of cores made available to I/O-heavy steps such as WSClean reordering and imaging.

#### `tmpdir_wsclean`: Temporary directory for WSClean *(optional)*

Path to a temporary directory used by WSClean during the visibility reordering phase. Pointing this at fast local storage can significantly reduce runtime.

---

## Workflow Structure

```text
Average Data
  ↓
Make Facet Layout  (skipped if facet_region_file is provided)
  ↓
Intermediate Resolution Imaging
  ↓
Validate Image
```

---

## Step 1: Average Data

All input MeasurementSets are averaged in time and frequency to a lower resolution suitable for wide-field imaging. This reduces the data volume passed to WSClean and speeds up the imaging step.

## Step 2: Make Facet Layout

If no `facet_region_file` is provided, the facet tessellation is derived automatically from the first input MeasurementSet and the direction-dependent solutions. The layout is computed at an image size 10% larger than the requested `image_size` to ensure all facet boundaries fall safely within the imaged area, as this may otherwise result in deconvolution issues at the edge of the field.

## Step 3: Intermediate Resolution Imaging

WSClean images all averaged MeasurementSets jointly using facet-based direction-dependent calibration. The step outputs a full suite of MFS (multi-frequency synthesis) FITS images covering the entire field of view.

## Step 4: Validate Image

The primary-beam-corrected MFS image is passed through the 1″ image validation step, which assesses image quality and writes a CSV with the resulting validation scores. This output can be used to flag poor-quality images or to compare imaging runs.

---

## Outputs

#### `facet_region`: Facet layout region file

The DS9 region file describing the facet tessellation used during imaging, either derived automatically or passed through from the user input. Useful for provenance and for reusing the same layout in subsequent runs.

#### `MFS_image_pb`: Primary-beam-corrected MFS image

The main science image: a full-bandwidth, primary-beam-corrected FITS image at 1.5″ effective resolution.

#### `MFS_image`: Apparent-sky MFS image

The MFS image without primary beam correction, in apparent flux units.

#### `MFS_residual_pb`: Primary-beam-corrected MFS residual image

The residual image after model subtraction, primary-beam corrected. Useful for assessing deconvolution quality across the field.

#### `MFS_residual`: Apparent-sky MFS residual image

The residual image in apparent flux units.

#### `MFS_model_pb`: Primary-beam-corrected MFS model image

The deconvolved sky model image, primary-beam corrected.

#### `MFS_model`: Apparent-sky MFS model image

The deconvolved sky model image in apparent flux units.

#### `MFS_psf`: MFS point spread function image

The synthesised beam (PSF) image for the full bandwidth, useful for source characterisation and quality assessment.

#### `channel_model_images`: Per-channel model images

An array of FITS model images, one per imaging sub-band, produced alongside the MFS image. These can be used as input to predict steps in subsequent pipeline stages.

#### `validation_csv`: Image validation scores

A CSV file containing image quality metrics from the 1″ validation step, recording the outcome of the automated quality assessment.