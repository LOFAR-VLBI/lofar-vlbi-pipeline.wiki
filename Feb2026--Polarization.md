# Members: Vijay Mahatma, Shane O'Sullivan, Emanuele De Rubeis, David Alonso

## Main aim: implement the polarization imaging and RM-synthesis routines in PILOT

This workflow is supposed to be executed after delay calibrator or target self-calibration. The structure of the main workflow, namely `polarization-imaging.cwl` is depicted in the following diagram.

<img width="1015" height="392" alt="Screenshot 2026-02-13 at 14 17 33" src="https://github.com/user-attachments/assets/a1cf81d3-db33-4d6c-9c1c-f1db03271316" />

This workflow can be executed using flocs-runners (https://github.com/vijaymahatma/flocs-runners/tree/patch-1) as
```
flocs-run vlbi polarization-imaging <path/to/ms> <optional-args>
```
A list of the supported arguments can be obtained with `flocs-run vlbi polarization-imaging --help`
<img width="1208" height="482" alt="Screenshot 2026-02-13 at 14 50 55" src="https://github.com/user-attachments/assets/c1391a08-38b3-402f-a392-9dc32c00906d" />

### `wsclean_pol.cwl`
This steps produces the channel images in different Stokes parameters. By default, `-pol IQUV` is used, to ensure the primary-beam correction within WSClean. Useful parameters for polarization, such as `-join-polarization` and `-squared-channel-joining` are also used. To limit the computational complexity of the imaging, we limited `-multiscale-max-scales 3`. By default, 480 channels are produced as outputs.


### `concat_pol.cwl`
This step executes a Python script to concatenate the channel images in Stokes Q and U produced by WSClean. Once checking the correct number of channels (with respect to the expected ones, given by `-channels-out`), it combines channel images in Stokes Q and U cubes, required by the `rmsynth3d` tool. It automatically removes blank channels, and also channels with an average QU noise above 5 times the median noise of the channels. Finally, it also produces a text file with the list of "valid" frequencies and average QU noises, to be provided to RMTools in the next step.


### `run_rmtools.cwl`
The final steps consists in running the `rmsynth3d` command for the RM-synthesis on the Stokes Q and U cubes. Several optional arguments can be provided to RMTools ([see the wiki](https://github.com/CIRADA-Tools/RM-Tools/wiki/RMsynth3D)).
