# Facet-imaging

By: Jurjen

We updated and tested the facet-imaging workflow. This includes:
* The addition of an option to provide extra averaging of the input MS, which is useful for lower resolution imaging. This needed a ValueFrom fix in the `sort_mses` step, because if the averaging is not used it returns an array with `[null, null, ...]`, which `first_non_null` does not pick up as null.
* The addition of an option to provide the Briggs weighting to the facet-imaging workflow, so a user can play around with different imaging weights.
* The addition of an option to provide the number of CPUs to the facet-imaging workflow for running WSClean imaging. If not given, the number of CPUs for WSClean is calculated based on the image size. This scales between 8 and 64 cores in steps of 4.
* A fix for warnings when returning PSF images.
* A bug fix for running `swarp` for mosaicing, where the image-pb FITS files were not provided to `swarp`.
* In an additional merge request, we have also made from `steps/dp3_prep_phasediff.cwl` a more general DP3 averaging step, which is now also being used in this facet-imaging workflow.

### Future
* Testing this on a full dataset to confirm everything works as it should