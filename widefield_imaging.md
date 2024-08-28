Group members: Jurjen de Jong, Emmy Escott, and Frits (sometimes),

The main for this week was to convert the widefield faceting imaging techniques to a CWL workflow and to test this new pipeline.

The main tests are done using the newly completed Boötes 1.2" imaging. To verify that the new CWL workflow is working as expected, we first manually run the previous widefield imaging techniques (de Jong et al. 2024) which is roughly 4 times slower than the new techniques implemented in the CWL workflow. This test was done one a single 2MHz subband for a single facet which has the largest averaging factor.

We confirm that the subtraction of sources outside the desired facets is successful (See below,left is the 0.3" image, right is the 1.2". ).   
![sucess_subtract](https://github.com/user-attachments/assets/9c25a5b6-e097-423b-aa96-ff9c8dd8d6b8)

We also show an extended source within the imaged facet below, left is the 0.3" image, right is the 1.2".
![manual_onesubband](https://github.com/user-attachments/assets/59cdf2ec-2667-401b-be93-286d066e7f8b)



