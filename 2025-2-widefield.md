## Group members
* Emmy Escott
* Frits Sweijen
* Jurjen de Jong

## Goals of the group
* Develop automatic direction-dependent calibration workflow that takes the data after delay-calbration and returns a set of final solutions, without the need of human intervention. This follows from the [Busy Week February 2024](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/wiki/Automatic-direction-dependent-calibrator-selection).
* Make workflow for 1.2" imaging after the direction-dependent workflow
* Make workflow for post-processing (flux-scaling and astrometry)
* Plan next steps

## Results

![Frame(8)](https://github.com/user-attachments/assets/b3924e92-962e-439e-9580-64a86d0080c3)

### Automatic direction-dependent calibration
* We wrote a CWL workflow that wraps split-directions (to split out directions of potential calibrators) with calibrator selection and 2 calibration steps:
  1. 6" DDE-calibration in facet-mode with `facetselfcal`.
  2. 0.3" phase-up postage stamp calibration with `facetselfcal` with resetting (most of) the Dutch stations and automatically determined parameters, depending on their phasediff-score (see Section 3.3.1 from de Jong et al. (2024; https://arxiv.org/pdf/2407.13247)).
* Updated `facetselfcal` such that it can perform eary-stopping selection when self-calibration has converged. This depends on 3 criteria:
  1. Neural network score below <0.5, which means that the image has no or very minor artefacts (see Figure 1).
  2. Dynamic range and RMS have improved compared to the initial image (see Figure 2).
  3. Solutions are stable, which means that the solutions haven't changed significantly compared to the previous cycle (see Figure 3).

`facetselfcal` can based on these criteria determine if self-calibration converged or starts to diverge (see Figure 4 for an extreme case).
* The final output of the workflow returns the merge of the best solutions of the best calibrators into a final solution file, which is the input of the   1.2" imaging step.
* We are also adding a postage-stamp mode, that only runs the relevant calibration steps for postage stamp imaging and skips the wide-field steps.
* Split-directions has also more flexibility, by accepting MeasurementSets that have in-field calibration solutions already applied.

<img src="https://github.com/user-attachments/assets/4c9b7d20-2bc3-49e5-a38c-b002ad4385aa" width="800" alt="Description of image">

<img src="https://github.com/user-attachments/assets/55402f36-3a6e-4974-bbfd-017777ae9f9f" width="800" alt="Description of image">

_Figure 1: Neural network deciding when image is 'good enough', where scores below 0.5 are good._

<img src="https://github.com/user-attachments/assets/a60899d8-d5fb-424d-aa4c-524a9f1bf969" width="400" alt="Description of image">

_Figure 2: RMS and dynamic range as a function self-calibration cycle._

<img src="https://github.com/user-attachments/assets/31001c81-318d-499b-803a-47488c4fb7ca" width="400" alt="Description of image">

_Figure 3: Solution stability as a function of self-calibration cycle, where the current solution set is compared with the previous one. The metrics are: the standard deviation of the difference in phases and the standard deviation of the ratio in amplitudes._

<img src="https://github.com/user-attachments/assets/65b2f87b-ea5d-43bc-9a9b-d5cc300bacef" width="400" alt="Description of image">

_Figure 4: Converging or diverging self-calibration._

![image](https://github.com/user-attachments/assets/e64cf413-5875-4076-b56a-bfcb10dba755)

_Figure 5: Workflow corresponding to dd-calibration.cwl workflow._


### Postprocessing CWL Workflow

* Wrote a CWL workflow for postprocessing wide-field images (`postprocessing.cwl`), containing: 
1.  `source_finding.cwl` - creates `source_catalouge.fits` containing detections above threshold limit of 5sigma (default) for both pixel and island detections for an input image using `pyBDSF`.
2.  `astrometry.cwl` - creates `.png` file which demonstrates the astrometry offsets between input catalouge (e.g. LoTSS) and image catalouge. Also creates two `.csv` files, one containing the RA offsets, and the other Dec offsets.
3.  `flux_scaling.cwl` - creates `.png` file demonstrating the variation in log space of the flux between the LoTSS 6 arcsec catalouge and source catalouge produced in `source_finding.cwl`. Also produces `.csv` file containing the flux scaling between image flux and LoTSS flux.

Ran CWL workflow on Bootes 1.2" resolution image which shows manageable offsets in both astrometry and flux scaling which require correcting (as expected).

<img src="https://github.com/user-attachments/assets/b1f5a5ee-299a-4878-85b5-b8478b186882" width="700">

_Figure 6: Product of `astrometry.cwl` for the Bootes 1.2" image. Shows the offset in both RA and DEC between optRA and optDec from optical crossmatches for the 6" image, and the positions of sources from the source catalouge produced from `source_finding.cwl`._ 

<img src="https://github.com/user-attachments/assets/180a3ae5-9e0d-4e22-a329-92fc11878b87" width="500">

_Figure 7: Product of `flux_scaling.cwl` for the Bootes 1.2" image. Shows variation in flux measurements from pyBSDF for 1.2" image against flux measurements from LoTSS Deep. Solid black line demonstrates the 1-1 line between values._ 

### Intermediate resolution imaging

Workflow for creating an intermediate resolution imaging has been written: https://git.astron.nl/RD/VLBI-cwl/-/merge_requests/75

![Frame(7)](https://github.com/user-attachments/assets/a7f5c5b6-9961-4843-9d26-fc11326301e8)

It will take a delay-calibrated input dataset and direction-dependent calibration solutions, from which the image will be created.

### Facet subtraction

https://git.astron.nl/RD/VLBI-cwl/-/merge_requests/69

All implemented and used on Bootes. Final workflows currently being tested on EDF-N and EN1.
![Frame(11)](https://github.com/user-attachments/assets/ad096be4-57ee-4b4b-9f3f-1bf43e46d04d)

### Sub-arcsecond resolution facet imaging

https://git.astron.nl/RD/VLBI-cwl/-/merge_requests/78

Workflows for the final 0.3" and 0.6" facet imaging have been drafted.

![Frame(10)](https://github.com/user-attachments/assets/8dac9a67-7c27-4ac3-830a-e97176b6dd56)

### Next steps

* For postprocessing scripts, incorporate corrections to the astrometry as well as flux scaling and merge into VLBI_CWL. Also check facet variation, may have to for this workflow for individual facets and correct facets individually. Also incorporate a SNR cut off to ensure mainly using compact sources to determine offsets/variations.

* Testing, testing, testing ... Using new observations for fine-tuning automated DD calibration parameters (currently only based on ELAIS-N1 data).

* Test and update automatic selection of the best delay calibrator. This is still a weak point for an end-to-end automated processing chain.

* Automated calibration parameter-tuning for delay calibration (similar to DD calibration parameters). This is currently still a manual step.

* Automated post-calibration after facet-subtraction to refine image quality. This has so far only been tested on a few facets from ELAIS-N1.

* Extra busyweek to review all the merge requests.

* Discuss in-band spectral indices correction during delay calibrator stage to reduce astrometry/flux scaling required at end of pipeline