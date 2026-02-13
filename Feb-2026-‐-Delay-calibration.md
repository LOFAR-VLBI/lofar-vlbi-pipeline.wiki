**Group members**: Tom Higginson, Jurjen de Jong, Frits Sweijen, Bénite Tantely

**General goals**: improve the validation and run the delay calibration on Tom and Benite's data to see how they perform, general improvements to the workflow

## Solution validation for automatic delay calibrator selection
**Relevant ticket(s):** [PILOT|I90](https://github.com/LOFAR-VLBI/pilot/pull/90)

**Relevant PR(s):** [PILOT|PR90](https://github.com/LOFAR-VLBI/pilot/pull/90)

Users provide a list of delay calibrator candidates to the pipeline. These are sorted by a quality metric derived by comparing LBCS and the "phasediff score" and finding a reasonably well correlating parameter space, which was derived [here](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/wiki/2024-11-28).

The pipeline has functionality automatically select the best candidate(s) based on the phasediff score by actually trying all of them, but could not yet validate the resulting calibration solutions. The pipeline will now validate the delay calibration solutions of all of the best calibrator candidates that are requested. For details on the validation itself, [see here](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/wiki/Validation).

## Delay calibration validation
**Relevant issue(s)**: [PILOT|I92](https://github.com/LOFAR-VLBI/pilot/issues/92)

**Relevant PR(s)**: [PILOT|PR93](https://github.com/LOFAR-VLBI/pilot/pull/93)

General improvements to running the delay calibration workflow and adding functionality:

1. Pipeline will generate the input catalogues if not specified (triggered by the delay calibration catalogue not being given).
2. Source lists are vetted more strictly during skymodel generation to prevent spurious crashes if this produces no models.
3. Workflow has been cleaned up and streamlined and phasediff calculation and selection made more coherent between DI and DD.

The Pipeline can validate calibration solutions <insert link to other busyweek>, but could fail in scenarios that looked acceptable to the eye. For example, these phase solutions were rejected with a score that would imply terrible, unusable quality:

![alt](https://github.com/user-attachments/assets/9d4e7420-6ef3-4363-b6e7-c052153fde07)

The french station was also erronously labeled as low quality at certain times. We tracked this down to the slope search window for detrending the phases to be too small. A somewhat larger and finer window was found to be necessary for fast wrapping phases. The granularity has been increased and the range is now scaled by the number of detected wraps. The plots below show the quality as function of time for FR606 and SE607. A quality of 0 means garbage and 1 means perfect.

|old window|new window|
|-|-|
|![alt](https://github.com/user-attachments/assets/67a9210d-3298-4d92-b69d-eb9420c39cff)|![alt](https://github.com/user-attachments/assets/f66d12ff-3c2a-46d1-903d-802f079d4b26)|
|![alt](https://github.com/user-attachments/assets/b452d821-2deb-4c2c-b5fc-ef55863e8b36)|![alt](https://github.com/user-attachments/assets/cee5e96c-a52c-4381-a314-3308b5ac7f37)|

## General workflow
**Relevant issue(s)**: [PILOT|I66](https://github.com/LOFAR-VLBI/pilot/issues/66), [PILOT|I69](https://github.com/LOFAR-VLBI/pilot/issues/69), [PILOT|I71](https://github.com/LOFAR-VLBI/pilot/issues/71), [PILOT|I73](https://github.com/LOFAR-VLBI/pilot/issues/73), [PILOT|I77](https://github.com/LOFAR-VLBI/pilot/issues/77), [PILOT|I86](https://github.com/LOFAR-VLBI/pilot/issues/86)

**Relevant PR(s)**: [PILOT|PR70](https://github.com/LOFAR-VLBI/pilot/pull/70), [PILOT|PR76](https://github.com/LOFAR-VLBI/pilot/pull/76), [PILOT|PR91](https://github.com/LOFAR-VLBI/pilot/pull/91), [PILOT|PR72](https://github.com/LOFAR-VLBI/pilot/pull/72), [PILOT|PR81](https://github.com/LOFAR-VLBI/pilot/pull/81), [PILOT|PR87](https://github.com/LOFAR-VLBI/pilot/pull/87)

General improvements to the code and functionality have been made:

1. Input catalogues will be generated automatically by the pipeline if no delay calibrators list is given specified.
2. Source lists are vetted more robustly after delay calibrator model generation to prevent spurious crashes and calibration continuine without a valid model.
3. Phasediff calculation and selection has been made more consistent between DI and DD.
4. Input data is no longer modified when doing a LoTSS subtract. This means the full unaveraged data is now copied once, but is much safer in the grand scheme of processing.
5. Configuration files consolidated into a single directory as we were starting to get a bunch.

## Bug fixes
Benite's running uncovered a subtle bug in facetselfcal related to the recent Sisco updates. This has now been fixed [lofar_facet_selfcal|PR339](https://github.com/rvweeren/lofar_facet_selfcal/pull/339). The pipeline is now being rerun to compare the pipeline's automatic settings against a manual calibration.

<img width="2880" alt="image_009" src="https://github.com/user-attachments/assets/52774a52-2c67-4f73-8f3a-9138144bce31" />
<img width="2880" alt="image_009" src="https://github.com/user-attachments/assets/e30643e3-6a80-4776-94bf-bc52ce2a49dd" />
