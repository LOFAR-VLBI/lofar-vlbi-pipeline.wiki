# Plot Field

Below is an introduction to the `plot_field.py` script which should be run at the beginning of the LOFAR-VLBI pipeline. The script downloads the necessary catalogues needed to continue with the pipeline, plots relevant information regarding the field and provides some summary information in the command line. It also has some optional arguments which can provide additional diagnostic information regarding the field and potential delay calibrators. 

## Running the script 

The script requires a direction in which to query various catalogues. This can either provided by the `--RA` and `--DEC` command line arguments or by providing a measurement set with a phase center of your field of interest via the `--MS` argument. 

I will present various options using the pointing `P038+36` from the LoTSS DR2 release.

The minimal version of the script to run would be: 

`python3 plot_field.py --RA 38.599 --DEC 36.276`

This will download the LBCS catalogue within 1.5 degrees (`lbcs_catalogue.csv`), the LoTSS catalogue within 1.5 degrees (`lotss_catalogue.csv`) and any sources greater than 5Jy within 10 degrees (`extreme_catalogue.csv`). 

After this, it cross-matches LBCS and LoTSS information to produce the `delay_calibrators.csv` file and filters all LoTSS sources within 1.24 degrees and above 10mJy for the `image_catalogue.csv`. 

All of the previous radius limits and flux limits can be changed via command line options specific to your need. The defaults are chosen to align with the goals of the high-resolution reprocessing of LoTSS.


***


## Standard Plot

With the creation of these catalogues, the script continues by plotting a summary figure displaying information about the field, delay calibrators, bright sources and the direction of extreme sources outside the field that may affect results. 


![Standard Output](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/53266085/96924b1c-b31a-47a8-ad4c-df45b1204c3e)

The plot also indicates the distance between the pointing centre and the closest potential delay calibrator. The shaded regions indicate the loss of flux with radius based on standard frequency and time averaging used in the pipeline. 
