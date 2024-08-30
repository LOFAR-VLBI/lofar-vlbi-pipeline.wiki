Group members: _Jurjen de Jong, Emmy Escott, (Frits)_


### Introduction
The main goal for this week was to create a CWL wide-field imaging workflow that creates separate measurement sets for each facet after obtaining direction-dependent calibration solutions and after imaging at 1.2" resolution. The CWL workflow allows us to significantly reduce the needed wall-time for the final facet-imaging at sub-arcsecond resolutions, by parallelizing jobs over sub-bands and facets on an(y) HPC cluster with Toil. The workflow uses as input 1.2" model images, merged direction-dependent solutions, and direction-independent corrected measurement sets. The final output products are measurement sets for each facet, ready to image at any desired resolution. The full procedure is explained in detail in Section 4 in [de Jong et al. (2024)](https://arxiv.org/pdf/2407.13247) and is summarized in the following workflow diagram:

![widefield_imaging_old drawio](https://github.com/user-attachments/assets/73a0fb37-6221-4049-a43a-a975097aafea)

### Testing
Tests were done using the newly completed Boötes 1.2" imaging (Escott in prep.) and ELAIS-N1 data. To verify that the new CWL workflow is working as expected, we first manually ran with the strategy described in de Jong et al. (2024). This test was done one a single 2 MHz sub-band for a single facet.

We confirm that the subtraction of sources outside the desired facets is successful (See below,left is the 0.3" image, right is the 1.2". ).   
![sucess_subtract](https://github.com/user-attachments/assets/9c25a5b6-e097-423b-aa96-ff9c8dd8d6b8)

We also show an extended source within the imaged facet below, left is the 0.3" image, right is the 1.2".
![manual_onesubband](https://github.com/user-attachments/assets/59cdf2ec-2667-401b-be93-286d066e7f8b)

### Workflow improvements
Before we implemented the code into CWL, we made some updates that gave significant speed-ups to the subtraction step. This involves an additional step that first generates measurement sets by subtracting all sources from the data using the 1.2" models, followed by a step where sources from each facet are added only once. In this way, `wsclean` needs to predict less data compared to what we did before, which results in a speedup of a factor ~4 (for 30 facets), giving a speedup for the entire pipeline of a factor ~2. The new procedure is summarized in the following workfow diagram:

![widefield_imaging drawio](https://github.com/user-attachments/assets/4236f03a-8691-4c5f-9b3a-f61a96335276)

### Scratch space
In the final prediction step, we have added the option to run on scratch storage. This is crucial because, without it, you would require massive amounts of storage space since you are making copies of the full dataset for each facet and create additional (model) data columns (up to ~500 TB for a single observation). If `scratch` is set to `true` (the default and recommended setting), ensure that there is sufficient scratch storage on the nodes (at least ~1 TB per 15 cores), and be careful setting `--tmpdir-prefix` in your Toil command, as this overwrites the `/tmp` path to your scratch storage. Alternatively, you can set `scratch` to `false`, but be aware that you will need to limit the number of parallel prediction jobs to avoid excessive intermediate storage disk usage.

## Todos for after the busy week
* Confirm that the new workflow gives the desired output, using ELAIS-N1 data on Spider.
* Run the new workflow with Bootes data on Cosma on 1 subband after setting the correct --tmpdir-prefix and adding a job limit in toil.
* Run the new workflow on the full Bootes dataset with the correct --tmpdir-prefix and adding a job limit in toil.
* Start imaging the facet MS.
* Profiling the predict step with `wsclean`, such that we can investigate if there are more speedups that we can make within `wsclean`. This is done by Duncan from Surf.