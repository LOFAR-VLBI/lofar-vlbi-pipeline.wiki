**Group members: Leah Morabito, Roland Timmerman, Tim Shimwell, Neal Jackson, Pombili Christian**

As part of ongoing efforts towards the re-processing of LoTSS with the VLBI pipeline, one team was again dedicated to working on the LoTSS-HR pipeline this busy week. A variety of tasks were tackled this week, which we report on individually in the following sections

***

## Cataloguing

Substantial work was already performed prior to the busy week, so the following will cover more than just one week of work.

The cataloguing is intended to take the image output from the self-calibration and take several steps to produce a simple and robust catalogue.

First of all, the self-cal output needs to be evaluated to find the best (most reliable) fits image. All of the self-cal images are loaded (both original runs and optionally the re-run with DD-solutions applied), and the dynamic range and rms noise level is obtained for these images. If the dynamic range is below an acceptable threshold (currently set at 20), the selection automatically grabs the first image of the DD-applied run. Else, a score is calculated based on the rms, dynamic range and "negative" dynamic range with respect to the maxima of these metrics. This provides a score that ranges from 0 (worst) to 3 (best possible). The highest score is selected as the image to publish. At this point, inspection images are created in combination with contours from LoTSS for quality control, and a catalogue is written with the selected images per target.

If the human wants to, at this point, they can go through the images and manually set a flag in the aforementioned catalogue to indicate that this image suffers substantial problems. Alternatively, the cataloguing can skip ahead to the next phase. 

