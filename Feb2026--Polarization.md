# Members: Vijay Mahatma, Shane O'Sullivan, Emanuele De Rubeis, David Alonso

## Main aim: implement the polarization imaging and RM-synthesis routines in PILOT

This workflow is supposed to be executed after delay calibrator or target self-calibration. The structure of the main workflow, namely `polarization-imaging.cwl` is depicted in the following diagram.

<img width="1015" height="392" alt="Screenshot 2026-02-13 at 14 17 33" src="https://github.com/user-attachments/assets/a1cf81d3-db33-4d6c-9c1c-f1db03271316" />

### `wsclean_pol.cwl`
This steps produces the channel images in different Stokes parameters. By default, `-pol IQUV` is used, to ensure the primary-beam correction within WSClean. Useful parameters for polarization, such as `-join-polarization` and `-squared-channel-joining` are also used. To limit the computational complexity of the imaging, we limited `-multiscale-max-scales 3`. By default, 480 channels are produces as outputs.


### `concat_pol.cwl`
This step executes a Python script to concatenate the channel images in Stokes Q and U produced by WSClean. Once checking the correct number of channels (with respect to the expected ones, given by `-channels-out`), it combines channel images in Stokes Q and U cubes, required by the `rmsynth3d` tool. It automatically removes blank channels, and also channels with an average QU noise above 5 times the median noise of the channels. Finally, it produces also text file with the list of "valid" frequencies and average QU noises, to be provided to RMTools in the next step.


### `run_rmtools.cwl`

