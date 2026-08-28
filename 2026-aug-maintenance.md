# lofar-vlbi-plot
See https://github.com/LOFAR-VLBI/plot_field/issues/6

The NRAO servers hosting VLASS FITS images are having issues. We have updated lofar-vlbi-plot to no longer use NRAO, but instead the cutout service hosted at CADC via astroquery. This has the additional advantage that it doesn't have to download an entire VLASS tile to cutout a small source.