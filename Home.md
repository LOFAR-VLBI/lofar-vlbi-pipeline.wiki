# Welcome to the lofar-vlbi-pipeline wiki!

Here you will find information on how to run workflows to produce high-resolution (sub-arcsecond) images with the International LOFAR Telescope (ILT).

The LOFAR-VLBI pipeline is a calibration and imaging pipeline which includes all of LOFAR’s international stations.
It looks and solves for delays using an in-field calibrator within the field-of-view of the pointing.
The pipeline provides solution tables in h5parm format (see [de Gasperin et al. (2019)](https://www.aanda.org/articles/aa/full_html/2019/02/aa33867-18/aa33867-18.html), appendix C) and a self-calibrated, corrected dataset for this in-field calibrator.
The delay solutions are applied back to the original data, and from there the pipeline can split out smaller datasets in the desired target direction(s) within the field of view.

* [Before you begin](Before-you-begin).
* Long Baseline Calibrator Survey (LBCS) (links: https://lofar-surveys.org/lbcs.html, https://github.com/nealjackson/lbcs)
* [Software and installation](Software-and-installation)
* [Pipeline philosophy](Pipeline-philosophy)
* [Running the pipeline](Running-the-pipeline).
* Validating the outputs

# Long Baseline Working Group Documentation

* [Busy weeks](Busy-weeks)
* [LB memo series](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/wiki/LB%E2%80%90memos)

[Footer: acknowledgements]
