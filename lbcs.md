  The [Long Baseline Calibrator Survey (LBCS)](https://github.com/LOFAR-VLBI/lbcs) is now complete, and provides information on LOFAR-VLBI in-field calibrators across the sky. LBCS was made with 3-minute snapshot observations in 3MHz bandwidth of sources selected mainly from WENSS and the NRAO sky surveys.
  You should check that there is coverage for your field before you process your data. The lbcs_plot.py program will generate a plot of LBCS calibrators around any specified RA and Dec. There should normally be about 1 good calibrator source per square degree, but sparser south of dec 30.
  The catalogue can be queried through the [LBCS catalogue server](https://lofar-surveys.org/lbcs.html). The full catalogue is in lbcs_stats.sum, which contains one line per observation. See the references for the format and use of the catalogue.



References: Jackson et al. 2016, A&A 595, 86 [https://arxiv.org/abs/1608.02133](arXiv link) ; Jackson et al. 2022, A&A 658, 13 [https://arxiv.org/abs/2108.07284](arXiv link)


