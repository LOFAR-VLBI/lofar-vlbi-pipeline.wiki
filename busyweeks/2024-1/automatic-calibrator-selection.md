### Group members
* Emmy Escott
* Robert Jan Schlimbach
* Jonny Pierce
* Jurjen de Jong

### Goals of the group
Implement automatic selection of the best direction-dependent (DD) calibrators before and after self-calibration.

### Actions taken and results
* Labelling of 2000 selfcal cycle images for 160 different sources for the Convolutional Neural Network (CNN) training input - Two Labels used:
  * Continue - Further selfcal is still needed on the sources. Typically bright compact sources with remaining artifacts (see Example 1 below).

  * Stop - All cases where further selfcal no longer improves the image quality. Typically very faint sources or well-calibrated bright sources 
(see Example 2 and 3 below).
* Trained a CNN ([ResNet50](https://medium.com/@nitishkundu1993/exploring-resnet50-an-in-depth-look-at-the-model-architecture-and-code-implementation-d8d8fa67e46f)) on the 2000 labelled images from ELAIS-N1 and Bootes. The model achieved an accuracy of around 0.9. More images are required to obtain a value of precision. Training of 2000 images takes about 10 minutes up to 1 hour (depending on when the accuracy has converged).
* Tested pre-selection for 80 brightest sources in ELAIS-N1 with metric-based [scripts in CWL and Python](https://github.com/jurjen93/lofar_helpers/tree/master/source_selection/pre_selection). This script performs a _scalarphasediff_ solve with facetselfcal and uses the h5parm output to assess the amount of signal to calibrate on the longest baselines. During testing we were in particular interested in the best international stations to inspect the solutions and the optimal score. From this test, we found it is best to consider all LOFAR stations outside of the Netherlands, Germany, and Poland. The optimal circular standard deviation score between the phase RR and LL phase difference is below 2.4 for ELAIS-N1.
* Tested post-selection for 100 brightest sources in Bootes and 80 brightest sources in ELAIS-N1 with a metric-based Python [script](https://github.com/jurjen93/lofar_helpers/blob/master/source_selection/selfcal_selection.py). This script compares the RMS and dynamic range of the self-calibration images and verifies the solutions converges (see Examples 4 and 5). It selects sources that are stably improved during self-calibration and selects for each source the best self-calibration cycle. On top of the time the automatic selection saves a user, after additional improvements during testing, we found the script to perform similarly to (and sometimes better than) visual inspection - “better than” in the sense that it quantifies the quality of the self-calibration based on multiple metrics at the same time, which cannot be done properly by eye.
* All selection steps will be able to remove human interaction with the direction-dependent calibrator selection. On top of that, will the CNN help to reduce self-calibration time due to the addition of an early stopping when self-calibration output is ‘good enough’. We expect here a speedup by a factor 2, which is for an average 8h LOFAR dataset about 1.5 hours reduction per source. This is more than what is added by the additional selection steps (pre-selection takes about 15 minutes, the post-selection takes about 1 minute, CNN is just a few seconds).


Example 1: Bright compact source considered good enough to **continue** self-calibration:

![image](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/18346230/65e3be24-9ca6-48f5-9004-268bd86631fb)

Example 2: Source considered to be too faint to calibrate on and therefore needs to **stop** self-calibration at cycle 0:

![image](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/18346230/cbc8ae71-c24d-409b-88c8-88850e7cccd7)

Example 3: Source considered to be ‘good enough’ after several rounds of self-calibration and strong calibration improvements. This source can therefore **stop** self-calibration:

![image](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/18346230/8709d573-b3b9-43cb-b261-6fb9f0ce1608)

Example 4: Stable self-calibration output post-selection --> RMS and dynamic range are going down:

![image](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/18346230/519bcc34-df9b-48bd-937e-3e4d386bd70f)

Example 5: Unstable self-calibration output post-selection --> RMS and dynamic range are going up:

![image](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/18346230/517eff8b-6081-4737-bb4b-88c1db4927cc)

### Future outlook

#### Short term:
1. Add additional dropout layers to the CNN which will help determine the uncertainty on the label.
2. Increase sample size of labelled data for training CNN.
3. Test pre-and post-selection on sources from other LOFAR observations.
4. Write CWL step for post-selection
5. Add pre-and post selection steps to VLBI CWL

Our result of the busy week corresponds to this flowchart:

![firstversionDDcal-pipeline drawio](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/18346230/880c1dd5-4cc1-4ca2-8981-06bf95f00cc3)



#### Long term:
1. Implement initial facetselfcal calibration parameters based on pre-selection scores.
2. Implement a feedback loop that adjusts the facetselfcal parameters during self-calibration, based on CNN model scores.
3. Implement a feedback loop that adjusts the facetselfcal parameters (or re-runs facetselfcal) based on post-selection output.

The ultimate goal corresponds to this flowchart:

![Untitled Diagram drawio(1)](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/18346230/99ffe1b1-a5a2-41a8-8216-2e1f198c57fb)


