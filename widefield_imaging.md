Group members: Jurjen de Jong, Emmy Escott, (Frits and Duncan)

The main goal for this week was to create a CWL wide-field imaging workflow that creates separate measurement sets for each facet. This allows us to do the final facet-imaging for facets individually and for different resolutions in a reasonable wall-time. The workflow needs to be able to run on an(y) HPC cluster with Toil. The workflow uses 1.2" model images, merged direction-dependent solutions, and direction-independent corrected measurement sets to subtract sources outside each facet. The final output are measurement sets for each facet, ready to image at any desired resolution. The full procedure is explained in detail in Section 4 in [de Jong et al. (2024)](https://arxiv.org/pdf/2407.13247) and is summarized in the following workflow diagram:

![widefield_imaging_old drawio](https://github.com/user-attachments/assets/73a0fb37-6221-4049-a43a-a975097aafea)

Tests were done using the newly completed Boötes 1.2" imaging (Escott in prep.) and ELAIS-N1 data. To verify that the new CWL workflow is working as expected, we first manually ran with the strategy described in de Jong et al. (2024). This test was done one a single 2MHz subband for a single facet which has the largest averaging factor.

We confirm that the subtraction of sources outside the desired facets is successful (See below,left is the 0.3" image, right is the 1.2". ).   
![sucess_subtract](https://github.com/user-attachments/assets/9c25a5b6-e097-423b-aa96-ff9c8dd8d6b8)

We also show an extended source within the imaged facet below, left is the 0.3" image, right is the 1.2".
![manual_onesubband](https://github.com/user-attachments/assets/59cdf2ec-2667-401b-be93-286d066e7f8b)

Before we implemented the code into CWL, we made some updates that gave significant speed-ups to the subtraction step. This comprises of an extra step that creates measurement sets where all sources are subtracted from the data, using the 1.2" models. In this way, wsclean needs to predict less data, which results in a speedup of a factor ~4 (for 30 facets), giving a speedup for the entire pipeline of a factor ~2. This data is the input for a next step where we add back the data corresponding to each facet. This is summarized in the following workfow diagram:

![widefield_imaging drawio](https://github.com/user-attachments/assets/4236f03a-8691-4c5f-9b3a-f61a96335276)

In the final predict step, we added the option to run the step on scratch. This is important, as you need otherwise to copy the full data 30 times to the Share storage on your cluster (which could go up to ~120 TB for 1 observation). Using scratch space, we also increase the speed of the prediction step.

With Duncan from Surf we are also profiling the predict with wsclean, such that we can investigate if there are speedups that can be made within wsclean as well.

### Todos for after the busy week
* Confirm that the new workflow gives the desired output, using ELAIS-N1 data on Spider.
* Run the new workflow with Bootes data on Cosma on 1 subband.
* Run the new workflow on the full Bootes dataset.
* Create a CWL workflow for imaging after splitting out the measurement sets (we already have the Python scripts for this from de Jong et al. 2024).
