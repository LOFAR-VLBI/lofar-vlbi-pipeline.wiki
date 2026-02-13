**Relevant issue(s)**: [PILOT|I36](https://github.com/LOFAR-VLBI/pilot/issues/36)

**Relevant PR(s):** [PILOT|PR50](https://github.com/LOFAR-VLBI/pilot/pull/50)

One of the last steps for widefield imaging is to combine the facet images into a single mosaic. This functionality has now been merged into the pipeline using [Swarp](https://www.astromatic.net/software/swarp/). Options for WSClean's restoring beam are exposed to allow a user-specified restoring beam. Functionality to automatically find a common restoring beam is left for future ticket(s).