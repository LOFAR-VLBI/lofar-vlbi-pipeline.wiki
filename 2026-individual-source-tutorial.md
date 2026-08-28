**Group members:** Jonny Pierce, Cathy Horellou, Roland Timmerman

***

To help novice LOFAR-VLBI users, we are aiming to set up a tutorial similar to the classic [VLA continuum tutorial](https://casaguides.nrao.edu/index.php?title=VLA_Continuum_Tutorial_3C391-CASA5.5.0). This LOFAR-VLBI tutorial should form a central resource for new users, directing them to all the other relevant documentation and guiding them through the standard VLBI pipelines without any other supervision required.

The tutorial will be guide the users through the processing using a standard observation such that the users can directly compare their outputs to the tutorial reference outputs.

We have been working on running the pipelines on a LOFAR observation (P147+52) and uploading the reference material to this wiki along with detailed steps to follow and explanations about what each step is doing, with sufficient detail that the user should in principle be able to write up a data reduction section in a paper after having read it. The object is a bright FRII source for which complex structure not visible in LoTSS is revealed by the LOFAR-VLBI imaging.

The tutorial consists of several pages, accessible via a main menu: [Individual Source Tutorial](Individual-Source-Tutorial%3A-Complex-structure-in-an-FRII-source-revealed-by-LOFAR%E2%80%90VLBI). We have mainly worked on the first four chapters: software (in progress), data downloads (first draft completed), LINC calibrator (first draft completed) and LINC target (in progress).

## Next steps

* We will finish the remaining chapters. This will involve further running of the pipelines to obtain reference outputs -- we need to not forget to add in a plot_field.py run somewhere in the tutorial as well.
* Novice users should test this tutorial to help find any shortcomings