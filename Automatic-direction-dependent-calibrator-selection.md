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

| Description | Example |
| --------- | ------- |
| Bright compact source considered good enough to **continue** self-calibration | ![image](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/18346230/65e3be24-9ca6-48f5-9004-268bd86631fb) |
| Source considered to be too faint to calibrate on and therefore needs to **stop** self-calibration at cycle 0 | ![image](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/18346230/cbc8ae71-c24d-409b-88c8-88850e7cccd7) |
| Source considered to be ‘good enough’ after several rounds of self-calibration and strong calibration improvements. This source can therefore **stop** self-calibration: | ![image](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/18346230/8709d573-b3b9-43cb-b261-6fb9f0ce1608) |
| Stable self-calibration output post-selection --> RMS and dynamic range are going down | ![image](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/18346230/519bcc34-df9b-48bd-937e-3e4d386bd70f) |
| Unstable self-calibration output post-selection --> RMS and dynamic range are going up  | ![image](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/18346230/517eff8b-6081-4737-bb4b-88c1db4927cc) |


### Future outlook


| Short term:<br> 1. Add additional dropout layers to the CNN which will help determine the uncertainty on the label.<br> 2. Increase sample size of labelled data for training CNN.<br> 3. Test pre-and post-selection on sources from other LOFAR observations.<br> 4. Write CWL step for post-selection.<br> 5. Add pre-and post selection steps to VLBI CWL<br> Our result of the busy week corresponds to this flowchart: | ![firstversionDDcal-pipeline drawio](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/18346230/880c1dd5-4cc1-4ca2-8981-06bf95f00cc3) |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------|
| Long term:<br> 1. Implement initial facetselfcal calibration parameters based on pre-selection scores.<br> 2. Implement a feedback loop that adjusts the facetselfcal parameters during self-calibration, based on CNN model scores.<br> 3. Implement a feedback loop that adjusts the facetselfcal parameters (or re-runs facetselfcal) based on post-selection output.<br>The ultimate goal corresponds to this flowchart: | ![Untitled Diagram drawio(1)](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/18346230/99ffe1b1-a5a2-41a8-8216-2e1f198c57fb) |


### Model description:
We use a imagenet1k pretrained ResNet 50 backbone as feature extractor, and a 2-layer Linear(2048,2048)-ReLU-Linear(2048,1) classifier.


### Soft-/Hardware implementation
We make use of PyTorch as the main backbone of the Neural Network training, and we use PyTorch Lightning to remove as much boilerplate and make the implementation as general as possible. Using PyTorch lightning, running on various devices and machines should be straightforward.
We calculate the BCE loss, accuracy, and mean average precision, and log these in tensorboard. 

We use a Nvidia A100 SXM 40GB GPU, and with a batch-size of 32 we use 12GB of VRAM. We are mainly bottlenecked by the CPU/dataloading as the GPU is idle ~75% of the time. The CPU we use is a Intel ICX, and we have an allocation of 18 cores.

![image](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/5969044/f22d893d-7bfa-41c7-a6e8-42b29cf75c60)


### Input data

The original .fits dataset has an exponential decay marginal distribution of pixel values: 

The issues are that 1. since this is an exponential decay function, meaning the displayed values around x=0 occur orders of magnitudes more often than values further away from x=0, which is something that Neural Networks usually cannot handle well, as they expect marginal distributions of pixel values which are in the same order of magnitude, and 2: the image has a single channel, whereas the pretrained models we want to use as feature extractors expect an RedGreenBlue (RGB) input.  

Therefore we first apply a logarithmic transformation to the data, with a linear section close to `x=0` (SymLogNorm with linear threshold), then we convert the data to RGB with the matplotlib `RdBu_r` colormap.

| Original | ![image](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/5969044/57bac632-e526-4f69-a0d4-d6bafdb8bf4a)|
|---------------------|------|
| After preprocessing | ![image](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/5969044/a3c2821d-e4b2-4cd5-8566-b225efb7140d) |



### Output data
Clearly the model is overfitting on the training data, as it is at some point regularly hitting 100% accuracy, and we can see the validation curves getting worse after a while.

|            | Accuracy                                                                                                        | Average Precision                                                                                               | BCE loss                                                                                                        |
|------------|-----------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|
| Training   | ![image](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/5969044/be236277-1707-4dcf-8071-52a5b1e31729) | ![image](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/5969044/3668a932-6bb9-47b5-ad03-ef37fb8d8818) | ![image](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/5969044/4cb84635-1afe-49b2-900b-7f4a70558e25) |
| Validation | ![image](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/5969044/34bb5e68-41a4-47de-bf48-3d50dac97513) | ![image](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/5969044/7ac8b2a4-3865-4e18-80d8-5e74cca17ac5) | ![image](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/5969044/3d9a57f8-da9b-48c3-9cd7-a09b178d3a8a) |



### Future improvements
- Training:
  - Fix data-preprocessing CPU bottleneck
- Inference:
  - Implement script to enable simple single-image inference (model loading -> data preprocessing -> output)
  - Integrate inference script in selfcal pipeline
- Model improvements:
  - Add input data augmentation such as through albumentations https://github.com/albumentations-team/albumentations to make the model more robust to slightly different input data. The augmentations do not necessarily need to be limited to those actually found in nature, since the main goal is to make the model more robust, not necessarily 'better' from a absolute performance perspective.
  - Add variational dropout https://arxiv.org/pdf/1506.02557.pdf to 1. make the model more robust, 2. be able to quantify uncertainty in the model output, 3. check the dataset for the training samples that the model is the most uncertain about and verify whether these samples are correctly labelled.
  Practically this means adding dropout probably after the feature extractor, and after the first linear layer.
  - Try more aggressive data-normalization. Right now the input distribution is a pseudo log-normal distribution, which is _alright_ for model training, but converting the data to a true normal distribution should be better since NNs perform best if the input data is normally distributed. This normalization should be per-channel.
Sanity checks:  
- Check the data distributions of the training and validation sets. We cannot be sure that the distributions of the two sets match; neither the marginal distribution of pixel values nor marginal distribution of classes. To be checked:
  - What are the distributions of 'continue' and 'stop'?
      - What are the distributions of the various types of 'continue' and 'stop'? E.g. empty field, point-source, non-point-source, etc. 
  - What are the distributions of 'train' and 'validation'?




