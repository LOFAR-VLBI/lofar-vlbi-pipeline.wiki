First-order goal: use Gaia quasars to work out the actual astrometric accuracy. Needed for lens identification, e.g. here is a "raw" overlay of UKIDSS and LoTSS:

![lofarlens2](https://github.com/user-attachments/assets/af1deeaf-34cd-4813-b8ed-4703c4a83a12)


Pre-BW achievement: correlated ELAIS field radio positions with Gaia quasars. 104 objects, with deviations (multiplied by 2000) as follows:

![astrom_offsets](https://github.com/user-attachments/assets/c412e1a4-68a1-4037-babb-9f40e8a63c4d)

# Monday
Tidied raw offsets into field by rejecting outliers and taking exponential weights with distance (characteristic 0.4 deg):

![astrom_field](https://github.com/user-attachments/assets/54ed2358-478f-4c54-8fd3-6857600c59cd)

Working on deriving absolute astrometric accuracy from this...

# Tuesday
Median astrometric offset for ELAIS-N1 field measured at 65 mas, suggesting accuracy around twice as good as the ~120 mas suggested by de Jong et al. (2024) -- however, this didn't account for cos(DEC) factor attached to measurement of RA offset, so needs updating.


# Wednesday
Now accounting for cos(DEC) factor, ELAIS-N1 median astrometric offset estimated as a better 48 mas. Bootstrapping of these median values also suggests 48 mas, with 16th and 84th percentiles of 44 mas and 53 mas, respectively (10000 resamples; plot shown below).

![image](https://github.com/user-attachments/assets/6bd2805f-8726-42ce-ab08-1a280791954f)

Test of increasing the flux cut for the quasar matching in ELAIS-N1 to >400uJy to partially mimic the effects of a lower S/N standard (8-hour) observation performed. Found that although this reduces the number of cross-matches to around a half (53 rather than 104), the median astrometric offset remains relatively unchanged, at 50 mas.

First estimate of median offset for Lockman Hole field at ~100-110 mas, but further checks needed. Initial field plots shown below.

![Screenshot 2024-08-30 at 11 47 51](https://github.com/user-attachments/assets/7d0f9bde-5083-47c4-85de-fe1b62145df9)
![Screenshot 2024-08-30 at 11 48 25](https://github.com/user-attachments/assets/830a8e53-387a-461a-87b5-fdddecf4e444)

Poorer performance here is interesting, given the fact that the higher flux cut on ELAIS-N1 quasars (well above the minimum quasar flux detected in the Lockman Hole) didn't greatly affect the apparent astrometric accuracy. Thoughts are that this could be largely due to poorer ionosphere and corresponding corrections for the LH observations. However, as another possibility, does combining the four different sets of observations for ELAIS-N1 improve the centring of the source, due to improved average position (over range of ionospheric conditions)?

# Thursday
Removal of duplicate sources from high-resolution catalogue for Lockman Hole field (multiple high-res. detections matching same catalogued LoTSS source) and updated astrometric accuracy. Matches reduce from 53 to 47, with a minor change to the median offset -- now 97 mas rather than 108 mas. New field plot shown below.

![image](https://github.com/user-attachments/assets/78ab3964-9da8-40f0-9c8f-b048f04846ce)

First version of memo write-up completed.

Plot showing bootstrapping results for ELAIS-N1 and Lockman Hole median offsets side-by-side shown below.

![image](https://github.com/user-attachments/assets/63c8606f-b510-448d-aac1-725041b194be)

# Friday

Memo write-up finalised and Astrometry wiki page updated.

# Summary
- Tests of astrometric accuracy of LOFAR-VLBI images ELAIS-N1 and Lockman Hole fields performed, with ELAIS-N1 being noticeably better even after flux cut to mimic lower S/N observation -- median offset of 48 mas (50 mas after flux cut), compared with ~100 mas for Lockman Hole
- We can now use these results as references for future astrometric accuracy tests

# Future plans

- Look into any remaining potential issues that could affect astrometric accuracy that are not yet accounted for
- Use catalogues from LoTSS-HR imaging to conduct the same analysis - should have a good enough sample of sources soon
- Think about how to fold something to assess and possibly correct for astrometry into pipeline

A more detailed write-up of the methods and results is uploaded here in draft form: https://github.com/LOFAR-VLBI/lofar-lb-memos/blob/2044d21c967b96141fdd629bd8eda9721735a8e5/memo32.pdf



