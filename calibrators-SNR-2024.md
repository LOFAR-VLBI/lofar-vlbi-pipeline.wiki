**Group members: Frits Sweijen, Etienne Bonnassieux, Reinout van Weeren, Marco Bondi, Roland Timmerman**

***

Some difficulty is occassionally experienced with obtaining a sufficiently high signal-to-noise ratio (SNR) to perform delay calibration. This can occur due to an unfortunate lack of known bright compact sources, challenging ionospheric conditions or reduced sensitivity due to the beam. During this busy week, we explore the application of a technique whereby we stack multiple sources in the uv domain as described in [Lindroos et al. 2014](https://academic.oup.com/mnras/article/446/4/3502/2892665) to increase our SNR.

***

# Brief description of method

In order to gain signal-to-noise, it is key that whatever calibration solution is being derived is constrained by all sources at the same time. While `facetselfcal.py`/`DP3` can accept multiple measurement sets already, this is intended to be used for different time intervals on a single source, and therefore the self-cal will derive separate solutions per MS. To circumvent this, it is necessary to stack the different measurement sets in the uv domain and feed it into the self-cal as if it were a single MS. However, due to the different source structure contained within each MS, it is not possible to simply average these. Instead, we first divide the `DATA` column by the `MODEL` column to normalize every MS to a point source. As these then agree on the source structure, they can be averaged and fed into the self-cal. Finally, the derived calibration solutions (h5) then need to be applied to the original data sets in order to update the `MODEL` column and proceed to the next self-cal cycle. In summary, starting with a number of separate Measurement Sets, the following steps need to be performed:

1. Divide `DATA` by `MODEL` and write to `DATA_NORM`. In case of a lack of `MODEL`, simply copy `DATA` to `DATA_NORM`.
2. Update the visibility weights as `WEIGHT_SPECTRUM_PM` = `WEIGHT_SPECTRUM` * (abs(`MODEL`))^2.
3. Average the `DATA_NORM` columns weighted by `WEIGHT_SPECTRUM_PM` and write into a stacked MS. (PM for point source)
4. Sum `WEIGHT_SPECTRUM_PM` for each MS and write into `WEIGHT_SPECTRUM` of the stacked MS.
5. Derive calibration solutions as you wish
6. Apply these solutions to the original data sets to create a `CORRECTED_DATA` column.
7. Image `CORRECTED_DATA` for each MS to update `MODEL`.
8. Go back to step 1 until converged.

***




