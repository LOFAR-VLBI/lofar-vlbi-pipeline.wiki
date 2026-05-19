# `facet_imaging.cwl`

The workflow [`facet_imaging.cwl`](https://github.com/LOFAR-VLBI/pilot/blob/master/workflows/facet_imaging.cwl) produces per-facet images at a user-specified angular resolution and optionally mosaics them into a single wide-field image. It operates on per-facet MeasurementSets, which is the output from `facet_subtract.cwl` workflow, and pairs each one with a corresponding DS9 polygon region file used to trim the image to the facet boundary.

The workflow sorts inputs by name to ensure consistent pairing, images and trims each facet independently in parallel, and optionally runs [SWarp](https://www.astromatic.net/software/swarp/) to combine the trimmed facet images into a mosaic.

---

## Inputs

#### `msin`: MeasurementSets to image

An array of MeasurementSets, one per facet, that will be imaged. These are typically the subtracted, phase-shifted, and calibrated per-facet datasets produced by `facet_subtract.cwl`.

#### `pixel_scale`: Pixel size in arcseconds

The angular size of each output pixel. Together with `resolution`, this controls the image grid and the effective resolution of the output images.

#### `resolution`: Angular resolution for tapering

The target angular resolution passed directly to WSClean's Gaussian taper argument. The syntax follows WSClean conventions (e.g. `"1.2asec"`). This determines the effective resolution at which each facet is imaged.

#### `facet_polygons`: DS9 region files for trimming

An array of DS9 region files, one per facet, used to trim each image to its facet boundary after imaging. The array length must match that of `msin`; pairing is done by sorting both arrays by name.

#### `restoring_beam`: Restoring beam parameters *(optional)*

An optional array of three floats specifying the restoring beam to apply uniformly across all facets, following the WSClean convention of major axis, minor axis, and position angle. When omitted, WSClean determines the restoring beam automatically per facet.

#### `swarp_config`: SWarp configuration file *(optional)*

An optional SWarp configuration file. When provided, the workflow runs a final mosaicing step that combines all trimmed primary-beam-corrected facet images into a single wide-field mosaic. When omitted, the mosaicing step is skipped entirely.

---

## Workflow Structure

```text
Sort MSes by Name
Sort Facet Regions by Name
  ↓
Image & Trim
  ↓
Mosaic Facets
```

---

## Step 1: Sort Inputs by Name

Both the MeasurementSet array and the facet polygon array are independently sorted by name before any further processing. This guarantees that each MS is correctly paired with its corresponding polygon region file in the subsequent scatter step, regardless of the order in which they were supplied as inputs.

## Step 2: Image & Trim

Each MS–polygon pair is processed independently through a sub-workflow, with the scatter carried out as a dot-product over the two sorted arrays. For each facet, the sub-workflow:

- **Images** the MeasurementSet with WSClean at the specified `pixel_scale` and `resolution`, producing a full suite of MFS FITS products (primary-beam-corrected and apparent-sky images, residuals, model, and PSF).
- **Trims** the resulting images to the facet boundary defined by the paired DS9 polygon region file, discarding pixels outside the facet.

The step runs in parallel across all facets, with one independent imaging and trimming job per facet.

## Step 3: Mosaic Facets *(optional)*

If a `swarp_config` file is provided, the trimmed primary-beam-corrected facet images are combined into a single mosaic using SWarp. This step is skipped entirely when `swarp_config` is `null`.

---

## Outputs

#### `MFS_images_pb`: Primary-beam-corrected MFS images

An array of trimmed, primary-beam-corrected MFS FITS images, one per facet.

#### `MFS_images`: Apparent-sky MFS images

An array of trimmed MFS FITS images in apparent flux units, one per facet.

#### `MFS_residuals_pb`: Primary-beam-corrected MFS residual images

An array of trimmed residual images after model subtraction, primary-beam corrected, one per facet.

#### `MFS_residuals`: Apparent-sky MFS residual images

An array of trimmed residual images in apparent flux units, one per facet.

#### `MFS_models_pb`: Primary-beam-corrected MFS model images

An array of trimmed deconvolved sky model images, primary-beam corrected, one per facet.

#### `MFS_models`: Apparent-sky MFS model images

An array of trimmed deconvolved sky model images in apparent flux units, one per facet.

#### `MFS_psfs`: MFS point spread function images

An array of synthesised beam (PSF) images, one per facet, useful for source characterisation and quality assessment across the field.

#### `MFS_mosaic`: Wide-field mosaic image *(optional)*

A single FITS mosaic image produced by SWarp from all trimmed facet images. Only present when a `swarp_config` was provided; `null` otherwise.