# Plot Field

Below is an introduction to the `plot_field.py` script which should be run at the beginning of the LOFAR-VLBI pipeline. The script downloads the necessary catalogues needed to continue with the pipeline, plots relevant information regarding the field and provides some summary information in the command line. It also has some optional arguments which can provide additional diagnostic information regarding the field and potential delay calibrators. 

## Running the script 

The script requires a direction in which to query various catalogues. This can either provided by the `--RA` and `--DEC` command line arguments or by providing a measurement set with a phase center of your field of interest via the `--MS` argument. 