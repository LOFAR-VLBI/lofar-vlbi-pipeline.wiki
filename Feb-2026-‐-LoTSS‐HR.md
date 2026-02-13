**Group members: Leah Morabito, Roland Timmerman, Tim Shimwell, Neal Jackson, Pombili Christian**

As part of ongoing efforts towards the re-processing of LoTSS with the VLBI pipeline, one team was again dedicated to working on the LoTSS-HR pipeline this busy week. A variety of tasks were tackled this week, which we report on individually in the following sections

***

## Cataloguing

Substantial work was already performed prior to the busy week, so the following will cover more than just one week of work.

The cataloguing is intended to take the image output from the self-calibration and take several steps to produce a simple and robust catalogue.

First of all, the self-cal output needs to be evaluated to find the best (most reliable) fits image. All of the self-cal images are loaded (both original runs and optionally the re-run with DD-solutions applied), and the dynamic range and rms noise level is obtained for these images. If the dynamic range is below an acceptable threshold (currently set at 20), the selection automatically grabs the first image of the DD-applied run. Else, a score is calculated based on the rms, dynamic range and "negative" dynamic range with respect to the maxima of these metrics. This provides a score that ranges from 0 (worst) to 3 (best possible). The highest score is selected as the image to publish. At this point, inspection images are created in combination with contours from LoTSS for quality control, and a catalogue is written with the selected images per target.

If the human wants to, at this point, they can go through the images and manually set a flag in the aforementioned catalogue to indicate that this image suffers substantial problems. Alternatively, the cataloguing can skip ahead to the next phase. In this next phase, a lot needs to happen. First, PyBDSF is run on the selected image to produce a source and gaussian catalogue per postage stamp. Second, we need solutions for the astrometry and the flux scale. The astrometry is fixed by querying the GAIA quasar catalogue per postage stamp within 20 arcseconds of the center of the image and matching that to the brightest (peak) radio component in the image. A weighted average by S/N is used to find the best-fitting astrometric offset between the LoTSS-HR field and the GAIA quasars. Outliers are identified and excluded from this fit. An example is shown below of this astrometric fit on the test field P190+37:

<img width="720" height="630" alt="astrometry" src="https://github.com/user-attachments/assets/98ad02bb-1838-4c2b-a3af-459715d3e29d" />

Next, a solution for the absolute flux scale needs to be found. We match the flux scale to LoTSS using sources that are compact in both LoTSS-HR and LoTSS. For these sources, there is the best chance that their complete radio emission is recovered by the fitting. Practice shows that many compact sources in LoTSS-HR are actually identified with 2 gaussians by PyBDSF, so we also allow two gaussians within 1 arcsecond to count as "compact", in addition to the trivial case of 1 gaussian with an SCode of "S". We initially only considered LoTSS sources with an SCode of "S" as well, but we find that many brighter LoTSS sources do not get assigned an SCode of "S" due to calibration artefacts around the source. Therefore, following Emmy's Bootes paper, we also consider LoTSS sources with a peak-to-total flux ratio of 0.7 or higher as compact. With this strategy, we find all compact sources in both LoTSS-HR and LoTSS and using a weighted fit, obtain the flux scale factor that would make the LoTSS-HR images best match LoTSS, as shown below:

<img width="720" height="630" alt="flux_scale" src="https://github.com/user-attachments/assets/7275a7ca-6449-4ab7-8385-5e082bbd0463" />

It was considered whether the low-flux outliers could form a problem for the fit, but their impact seems insignificant, and applying an algorithm to exclude these sources would also come with its own systematics. After the astrometric and flux scale corrections have been determined, these are applied to both the .fits files and the preliminary catalogues. With these corrections applied, a (public) inspection image is made with LoTSS contours to show what is detected in the LoTSS-HR image. Basic information about the source is included in the plot. An example is shown below:

<img width="720" height="681" alt="ILTJ123912 68+371340 4" src="https://github.com/user-attachments/assets/549bac9e-4ea3-4b3a-a46a-2d85d8b35ed5" />

If the source was flagged during inspection, this is indicated with red capital letters in the bottom-right corner. The inspection plot is also used for component association. Several image contain either other LoTSS-HR sources or serendipitous detections. To correctly associate gaussian components with the targeted sources, the LoTSS contours are used to define the region within which gaussian components are considered to belong to the source. The base layer is selected, and of all the contours corresponding to the base layer, the contour that contains the LoTSS coordinate for the source is selected as the reference region. Outside of that, components are considered serendipitous detections. This _usually_ works well enough, though some LoTSS sources are so close together that their contours overlap.

Finally, the catalogues per target are combined into 1) a catalogue containing information per targeted LoTSS-HR source, 2) a gaussian component catalogue with all components associated with the previous catalogue, and 3) a serendipitous catalogue containing all detections that do not correspond to targeted sources.

To-do list:
- Write out the final catalogues
- Find and remove duplicates
- Try to further disentangle nearby sources using higher contours

## Automated processing

We have scripts for doing large-batch automated processing of fields for, e.g., a survey. These are written in python and meant to be run continuously in screen (or similar) on the login node of a cluster, and they handle everything from staging data through uploading final data products to a common surveys location. The scripts are a little outdated, and this week we wanted to make the following major changes:

* Use the new Stager API from ASTRON - including use of macaroons for downloading
* Use flocs-run instead of dedicated slurm scripts

The updates for this are super boring as it is just a lot of book-keeping kind of updates to code. Suffice to say, these changes have been implemented, along with changing the way threading is done. This has been updated on the change-to-flocs branch of the lotss-hba-survey repository in the LOFAR-VLBI organisation.

What remains to do is test everything, which requires processing a field from staging to finish. Usually this catches any final bugs in book-keeping. A known task still to do is to update the check_field function which looks at log files to see if a workflow has finished running, but for this we need to know what the log files will look like. 

## Self-Calibration on Contaminated Sources

I performed phase-only self-calibration on contaminated LOFAR sources using the `facetselfcal.py` pipeline within a Singularity container environment. I solved for scalar phase corrections with 2-minute solution intervals, which allowed me to track rapid ionospheric variations while maintaining sufficient signal-to-noise for stable calibration.

To mitigate contamination from extended diffuse emission, I used imaging settings with uniform-like weighting (robust = −1.5) and a uv-cut of 40 kλ, which effectively suppressed large-scale structure and focused on compact emission. I applied spatial smoothness constraints to the phase solutions (smoothness parameter = 40.0) to prevent spurious variations and overfitting, and I used single-channel (frequency-independent) solutions to improve the robustness of the calibration. 

The pipeline ran through up to 10 calibration cycles, iteratively refining both the source model and calibration solutions. Most sources showed noticeable improvement in image quality, although one source looked better before the calibration. 

### Results

Below are before-and-after comparisons for each source. **Left images** show the source before self-calibration, **right images** show results after self-calibration.

---

#### Source: ILTJ125325.79+303635.5

<table>
<tr>
<td><img width="700" alt="Before self-calibration" src="https://github.com/user-attachments/assets/5eb23495-a1ce-495a-8cf8-81d3417f0b3f" /></td>
<td><img width="700" alt="After self-calibration" src="https://github.com/user-attachments/assets/98bbedd5-754b-4bf5-9f05-b4d010b050cd" /></td>
</tr>
<tr>
<td align="center"><b>Before</b></td>
<td align="center"><b>After</b></td>
</tr>
</table>

---

#### Source: ILTJ131028.61+322045.7

<table>
<tr>
<td><img width="700" alt="Before self-calibration" src="https://github.com/user-attachments/assets/b513fd1d-4e2d-45eb-9423-efada47956af" /></td>
<td><img width="700" alt="After self-calibration" src="https://github.com/user-attachments/assets/9b327768-94dd-47a1-bda4-9c4f95ba0a79" /></td>
</tr>
<tr>
<td align="center"><b>Before</b></td>
<td align="center"><b>After</b></td>
</tr>
</table>

---

#### Source: ILTJ131059.34+323334.7

<table>
<tr>
<td><img width="700" alt="Before self-calibration" src="https://github.com/user-attachments/assets/7a26b147-5732-4b22-922b-603c840f4513" /></td>
<td><img width="700" alt="After self-calibration" src="https://github.com/user-attachments/assets/96d21cec-9ab1-4a60-a219-88136bd918c5" /></td>
</tr>
<tr>
<td align="center"><b>Before</b></td>
<td align="center"><b>After</b></td>
</tr>
</table>

---

#### Source: ILTJ132135.28+372633.7

<table>
<tr>
<td><img width="700" alt="Before self-calibration" src="https://github.com/user-attachments/assets/654c4f2b-e85b-436b-8f18-20410a1cec1f" /></td>
<td><img width="700" alt="After self-calibration" src="https://github.com/user-attachments/assets/26376b38-6abf-4a8b-8983-868cff3ab448" /></td>
</tr>
<tr>
<td align="center"><b>Before</b></td>
<td align="center"><b>After</b></td>
</tr>
</table>

---

#### Source: ILTJ134750.86+283624.3

<table>
<tr>
<td><img width="700" alt="Before self-calibration" src="https://github.com/user-attachments/assets/4be5d099-3b93-4776-a282-673f16b88831" /></td>
<td><img width="700" alt="After self-calibration" src="https://github.com/user-attachments/assets/d176c6c0-af1c-4af6-a697-a2637a6d9453" /></td>
</tr>
<tr>
<td align="center"><b>Before</b></td>
<td align="center"><b>After</b></td>
</tr>
</table>

---

#### Source: ILTJ132626.48+314759.6

<table>
<tr>
<td><img width="700" alt="Before self-calibration" src="https://github.com/user-attachments/assets/439841d9-c11d-497b-a803-431b944358f6" /></td>
<td><img width="700" alt="After self-calibration" src="https://github.com/user-attachments/assets/4c39e423-510b-468b-b275-ab5df9b22905" /></td>
</tr>
<tr>
<td align="center"><b>Before</b></td>
<td align="center"><b>After</b></td>
</tr>
</table>

---

#### Source: ILTJ132155.69+351037.5

<table>
<tr>
<td><img width="700" alt="Before self-calibration" src="https://github.com/user-attachments/assets/cf56e521-db41-4110-bb35-0b17e6d3dc3c" /></td>
<td><img width="700" alt="After self-calibration" src="https://github.com/user-attachments/assets/ae23e2ff-cde7-43d0-9fb6-8ec85dd98dc2" /></td>
</tr>
<tr>
<td align="center"><b>Before</b></td>
<td align="center"><b>After</b></td>
</tr>
</table>

---

#### Source: ILTJ134041.96+300834.8

<table>
<tr>
<td><img width="700" alt="Before self-calibration" src="https://github.com/user-attachments/assets/9ddb69b0-10b7-4752-b67d-f9aff1c8a3af" /></td>
<td><img width="700" alt="After self-calibration" src="https://github.com/user-attachments/assets/e70f24c8-0402-4e86-b8a4-c3db80e0ab78" /></td>
</tr>
<tr>
<td align="center"><b>Before</b></td>
<td align="center"><b>After</b></td>
</tr>
</table>

---
### Summary

The self-calibration process successfully improved image quality for 6 out of 8 sources, with clearer source morphology and reduced contamination artifacts visible in the calibrated images.


