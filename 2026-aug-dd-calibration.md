# General pipeline
See https://github.com/LOFAR-VLBI/pilot/issues/173

The facetselfcal configs are being rewritten to use DP3 antenna groups instead of resets where possible. This should be a small optimisation, reducing the need for multiple solves when different solution intervals etc. are used for different groups of stations.

# Calibration strategy
See https://github.com/LOFAR-VLBI/pilot/issues/170

A refinement to the direction-dependent calibration strategy was explored. Currently, the workflow operates as
- split out all candidate sources (something ~120 for S > 25 mJy)
- cut at phasediff score < 2.3 for promising candidates
- attempt selfcal
- validate images and solutions

This in principle wastes time and compute on
- phaseshifting to sources that ultimately are phasediff score > 2.3 (which can't be known beforehand)
- trying to calibrate sources that may not be strong enough on their own and thus will be rejected

Here we revised the strategy with three layers of calibrators:
- strong calibrators with score < 1.5
- weak calibrators with 1.5 < score < 2.6
- unsuitable calibrators
which are calibrated in top-down order, with the nearest solution from the previous layer pre-applied. This flow is illustrated in the diagram below.

<img width="1105" height="680" alt="image" src="https://github.com/user-attachments/assets/31c92e21-5c79-4146-b912-b78728def521" />

The improvements we hope to get from this:
- dd-calibration workflow being more optimal and returning more final calibration to reduce the need for further refinement of them
- the weak calibrators having a higher success rate because of the nearest strong calibrators
- the unsuitable sources getting close to their best possible image from being imaged with the nearest solutions
- more facets for widefield imaging, resulting in smaller facet images

The workflow has been tested on LockmanB, giving the following candidate layout (excluding sources <0.1 deg from each other):

<img width="1175" height="998" alt="phasediff_spatial" src="https://github.com/user-attachments/assets/1bf9d3b2-c3d6-43cb-9e60-659c5cee4946" />

<img width="946" height="932" alt="phasediff_scores" src="https://github.com/user-attachments/assets/f5b7f1c6-8947-48da-9ea9-67a4872d2ec1" />


Todo
- tweak the score thresholds to minimise rejection at each stage
- propagate rejected sources from strong -> weak and weak -> unreliable