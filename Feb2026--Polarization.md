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

Status 13/02/2026

The pipeline workflow can be executed using:
```
(flocs-runners_patch) [mahatmav@node097 vlbi-polarization-test]$ flocs-run vlbi polarization-imaging --msin=../Delay-Calibration_3C351_ep1_delaycal_ddf/facetselfcal/delaycal_ddf.ms.copy.avg --num-channels 6 --image-size 512 512
```
Currently you need to install a fork of flocs `pip install git+https://github.com/vijaymahatma/flocs-runners.git@patch-1' to run this.

The worfklow output looks like 
```
2026-02-13 12:36:20 [info     ] Generating VLBI polarization-imaging config
2026-02-13 12:36:20 [info     ] Using ms: ../Delay-Calibration_3C351_ep1_delaycal_ddf/facetselfcal/delaycal_ddf.ms.copy.avg for polarization imaging
2026-02-13 12:36:20 [info     ] Found 1 files                 
2026-02-13 12:36:22 [info     ] Using existing /beegfs/general/mahatmav/lofar/long_baseline/pipeline/LINC/.versions
2026-02-13 12:36:22 [info     ] Written configuration to mslist_VLBI_polarization-imaging.json
2026-02-13 12:36:22 [info     ] Running workflow with cwltool under singleMachine in /beegfs/general/mahatmav/lofar/long_baseline/3C351/vlbi-polarization-test/tmp.VLBI_polarization-imaging.g45c5egb
2026-02-13 12:36:22 [info     ] Running command:
cwltool --parallel --timestamps --disable-pull --singularity --tmpdir-prefix=/beegfs/general/mahatmav/lofar/long_baseline/3C351/vlbi-polarization-test/tmp.VLBI_polarization-imaging.g45c5egb/tmpdir_VLBI_polarization-imaging/ --outdir=/beegfs/general/mahatmav/lofar/long_baseline/3C351/vlbi-polarization-test/tmp.VLBI_polarization-imaging.g45c5egb/results_VLBI_polarization-imaging/ --log-dir=/beegfs/general/mahatmav/lofar/long_baseline/3C351/vlbi-polarization-test/tmp.VLBI_polarization-imaging.g45c5egb/logs_VLBI_polarization-imaging/ /beegfs/general/mahatmav/lofar/long_baseline/pipeline/pilot/workflows/polarization-imaging.cwl mslist_VLBI_polarization-imaging.json
[2026-02-13 12:36:26] INFO /beegfs/general/mahatmav/soft/conda/miniconda3/envs/flocs-runners_patch/bin/cwltool 3.1.20260108082145
[2026-02-13 12:36:26] INFO Resolved '/beegfs/general/mahatmav/lofar/long_baseline/pipeline/pilot/workflows/polarization-imaging.cwl' to 'file:///beegfs/general/mahatmav/lofar/long_baseline/pipeline/pilot/workflows/polarization-imaging.cwl'
[2026-02-13 12:36:27] INFO [workflow ] starting step image_qu
[2026-02-13 12:36:27] INFO [workflow ] start
[2026-02-13 12:36:27] INFO [step image_qu] start
[2026-02-13 12:36:28] INFO Using local copy of Singularity image vlbi-cwl_latest.sif found in /beegfs/general/mahatmav/lofar/long_baseline/pipeline
[2026-02-13 12:36:35] INFO [job image_qu] /beegfs/general/mahatmav/lofar/long_baseline/3C351/vlbi-polarization-test/tmp.VLBI_polarization-imaging.g45c5egb/tmpdir_VLBI_polarization-imaging/khlujpnr$ singularity \
    --quiet \
    run \
    --contain \
    --ipc \
    --cleanenv \
    --no-eval \
    --userns \
    --home \
    /beegfs/general/mahatmav/lofar/long_baseline/3C351/vlbi-polarization-test/tmp.VLBI_polarization-imaging.g45c5egb/tmpdir_VLBI_polarization-imaging/khlujpnr:/DUzSyY \
    --mount=type=bind,source=/beegfs/general/mahatmav/lofar/long_baseline/3C351/vlbi-polarization-test/tmp.VLBI_polarization-imaging.g45c5egb/tmpdir_VLBI_polarization-imaging/t313wkih,target=/tmp \
    --mount=type=bind,source=/beegfs/general/mahatmav/lofar/long_baseline/3C351/Delay-Calibration_3C351_ep1_delaycal_ddf/facetselfcal/delaycal_ddf.ms.copy.avg,target=/DUzSyY/delaycal_ddf.ms.copy.avg,readonly \
    --pwd \
    /DUzSyY \
    --net \
    --network \
    none \
    /beegfs/general/mahatmav/lofar/long_baseline/pipeline/vlbi-cwl_latest.sif \
    /bin/sh \
    -c \
    wsclean -verbose -log-time -no-update-model-required -apply-primary-beam -auto-mask 3.0 -auto-threshold 1.0 -baseline-averaging 7.74 -beam-size 0.3asec -channels-out 6 -j 24 -data-column CORRECTED_DATA -deconvolution-channels 3 -fit-spectral-pol 3 -gridder wgridder -join-channels -join-polarizations -mgain 0.7 -minuv-l 80.0 -multiscale -multiscale-max-scales 3 -multiscale-scale-bias 0.6 -name image -niter 150000 -nmiter 9 -parallel-deconvolution 2600 -parallel-gridding 4 -parallel-reordering 6 -pol IQUV -scale 0.075arcsec -size 512 512 -squared-channel-joining -taper-gaussian 0.3arcsec -temp-dir . -use-differential-lofar-beam -weight briggs -1.5 /DUzSyY/delaycal_ddf.ms.copy.avg > /beegfs/general/mahatmav/lofar/long_baseline/3C351/vlbi-polarization-test/tmp.VLBI_polarization-imaging.g45c5egb/logs_VLBI_polarization-imaging//image_qu/wsclean_qu.log 2> /beegfs/general/mahatmav/lofar/long_baseline/3C351/vlbi-polarization-test/tmp.VLBI_polarization-imaging.g45c5egb/logs_VLBI_polarization-imaging//image_qu/wsclean_qu_err.log
[2026-02-13 12:39:39] INFO [job image_qu] completed success
[2026-02-13 12:39:39] INFO [step image_qu] completed success
[2026-02-13 12:39:39] INFO [workflow ] starting step make_cubes
[2026-02-13 12:39:39] INFO [step make_cubes] start
[2026-02-13 12:39:39] INFO [job make_cubes] /beegfs/general/mahatmav/lofar/long_baseline/3C351/vlbi-polarization-test/tmp.VLBI_polarization-imaging.g45c5egb/tmpdir_VLBI_polarization-imaging/xt6iqoql$ make_pol_cubes.py \
    --qimages \
    /beegfs/general/mahatmav/lofar/long_baseline/3C351/vlbi-polarization-test/tmp.VLBI_polarization-imaging.g45c5egb/tmpdir_VLBI_polarization-imaging/4d48qyr4/stg1e5d6caf-5e2e-4f0a-a182-00dfe678f008/image-0000-Q-image.fits,/beegfs/general/mahatmav/lofar/long_baseline/3C351/vlbi-polarization-test/tmp.VLBI_polarization-imaging.g45c5egb/tmpdir_VLBI_polarization-imaging/4d48qyr4/stgfcf30e98-2a55-41e9-ac73-08ee719ce414/image-0001-Q-image.fits,/beegfs/general/mahatmav/lofar/long_baseline/3C351/vlbi-polarization-test/tmp.VLBI_polarization-imaging.g45c5egb/tmpdir_VLBI_polarization-imaging/4d48qyr4/stgae66c514-2a52-4391-85ed-7d3bb9438015/image-0002-Q-image.fits,/beegfs/general/mahatmav/lofar/long_baseline/3C351/vlbi-polarization-test/tmp.VLBI_polarization-imaging.g45c5egb/tmpdir_VLBI_polarization-imaging/4d48qyr4/stg67877a3f-5cb2-476c-8057-942c112012fb/image-0003-Q-image.fits,/beegfs/general/mahatmav/lofar/long_baseline/3C351/vlbi-polarization-test/tmp.VLBI_polarization-imaging.g45c5egb/tmpdir_VLBI_polarization-imaging/4d48qyr4/stga74b58e0-b4c4-42f4-8d59-228c10e7f85b/image-0004-Q-image.fits,/beegfs/general/mahatmav/lofar/long_baseline/3C351/vlbi-polarization-test/tmp.VLBI_polarization-imaging.g45c5egb/tmpdir_VLBI_polarization-imaging/4d48qyr4/stg77afc4a0-fb6f-49c9-bbd3-17c094f4e62f/image-0005-Q-image.fits \
    --uimages \
    /beegfs/general/mahatmav/lofar/long_baseline/3C351/vlbi-polarization-test/tmp.VLBI_polarization-imaging.g45c5egb/tmpdir_VLBI_polarization-imaging/4d48qyr4/stga8ad0ed2-eb0c-46b6-83a5-cc586244fd62/image-0000-U-image.fits,/beegfs/general/mahatmav/lofar/long_baseline/3C351/vlbi-polarization-test/tmp.VLBI_polarization-imaging.g45c5egb/tmpdir_VLBI_polarization-imaging/4d48qyr4/stg911f7f64-c163-41b3-b3b8-d166a9aed77a/image-0001-U-image.fits,/beegfs/general/mahatmav/lofar/long_baseline/3C351/vlbi-polarization-test/tmp.VLBI_polarization-imaging.g45c5egb/tmpdir_VLBI_polarization-imaging/4d48qyr4/stg40e3c199-5f26-4eaa-9e5a-9db893c6c751/image-0002-U-image.fits,/beegfs/general/mahatmav/lofar/long_baseline/3C351/vlbi-polarization-test/tmp.VLBI_polarization-imaging.g45c5egb/tmpdir_VLBI_polarization-imaging/4d48qyr4/stg45774ea5-0cad-4d1a-9929-4559d269a873/image-0003-U-image.fits,/beegfs/general/mahatmav/lofar/long_baseline/3C351/vlbi-polarization-test/tmp.VLBI_polarization-imaging.g45c5egb/tmpdir_VLBI_polarization-imaging/4d48qyr4/stg89603ad6-5ec1-46cc-8c50-03535b8ecdcc/image-0004-U-image.fits,/beegfs/general/mahatmav/lofar/long_baseline/3C351/vlbi-polarization-test/tmp.VLBI_polarization-imaging.g45c5egb/tmpdir_VLBI_polarization-imaging/4d48qyr4/stg13b1dc61-658b-4e13-8115-7e4b08b53b64/image-0005-U-image.fits \
    --imsize \
    512,512 \
    --nchan \
    6
Stokes Q cube written
Stokes U cube written
[2026-02-13 12:39:40] INFO [job make_cubes] completed success
[2026-02-13 12:39:40] INFO [step make_cubes] completed success
[2026-02-13 12:39:40] INFO [workflow ] starting step run_rmtools
[2026-02-13 12:39:40] INFO [step run_rmtools] start
[2026-02-13 12:39:40] INFO Using local copy of Singularity image vlbi-cwl_latest.sif found in /beegfs/general/mahatmav/lofar/long_baseline/pipeline
[2026-02-13 12:39:50] INFO [job run_rmtools] /beegfs/general/mahatmav/lofar/long_baseline/3C351/vlbi-polarization-test/tmp.VLBI_polarization-imaging.g45c5egb/tmpdir_VLBI_polarization-imaging/nu7y69ei$ singularity \
    --quiet \
    run \
    --contain \
    --ipc \
    --cleanenv \
    --no-eval \
    --userns \
    --home \
    /beegfs/general/mahatmav/lofar/long_baseline/3C351/vlbi-polarization-test/tmp.VLBI_polarization-imaging.g45c5egb/tmpdir_VLBI_polarization-imaging/nu7y69ei:/DUzSyY \
    --mount=type=bind,source=/beegfs/general/mahatmav/lofar/long_baseline/3C351/vlbi-polarization-test/tmp.VLBI_polarization-imaging.g45c5egb/tmpdir_VLBI_polarization-imaging/fe82v9zb,target=/tmp \
    --mount=type=bind,source=/beegfs/general/mahatmav/lofar/long_baseline/3C351/vlbi-polarization-test/tmp.VLBI_polarization-imaging.g45c5egb/tmpdir_VLBI_polarization-imaging/xt6iqoql/image-polcube-Q.fits,target=/var/lib/cwl/stg7ec82d5f-e586-42b9-a489-ad367d24ea4f/image-polcube-Q.fits,readonly \
    --mount=type=bind,source=/beegfs/general/mahatmav/lofar/long_baseline/3C351/vlbi-polarization-test/tmp.VLBI_polarization-imaging.g45c5egb/tmpdir_VLBI_polarization-imaging/xt6iqoql/image-polcube-U.fits,target=/var/lib/cwl/stgf3e4ad21-50b9-4b93-8881-151231da00bb/image-polcube-U.fits,readonly \
    --mount=type=bind,source=/beegfs/general/mahatmav/lofar/long_baseline/3C351/vlbi-polarization-test/tmp.VLBI_polarization-imaging.g45c5egb/tmpdir_VLBI_polarization-imaging/xt6iqoql/image_frequency_list.dat,target=/var/lib/cwl/stgf2726eac-d99e-40cf-93eb-928f16d8a742/image_frequency_list.dat,readonly \
    --pwd \
    /DUzSyY \
    --net \
    --network \
    none \
    /beegfs/general/mahatmav/lofar/long_baseline/pipeline/vlbi-cwl_latest.sif \
    run_rmtools.py \
    --d \
    0.3 \
    --freqs \
    /var/lib/cwl/stgf2726eac-d99e-40cf-93eb-928f16d8a742/image_frequency_list.dat \
    --l \
    150 \
    --output-prefix \
    target \
    --stokes-q \
    /var/lib/cwl/stg7ec82d5f-e586-42b9-a489-ad367d24ea4f/image-polcube-Q.fits \
    --stokes-u \
```

Currently the pipeline fails during running RMSynthesis, since it cannot locate run_rmtools.py
```
[2026-02-13 12:39:50] WARNING [job run_rmtools] exited with status: 255
[2026-02-13 12:39:50] ERROR [job run_rmtools] Job error:
("Error collecting output for parameter 'fdf_im_dirty': ../../pipeline/pilot/steps/run_rmtools.cwl:58:7: Did not find output file with glob pattern: ['*FDF_im_dirty.fits'].", {})
[2026-02-13 12:39:50] WARNING [job run_rmtools] completed permanentFail
[2026-02-13 12:39:50] ERROR [step run_rmtools] Output is missing expected field file:///beegfs/general/mahatmav/lofar/long_baseline/pipeline/pilot/workflows/polarization-imaging.cwl#image_polarization/run_rmtools/fdf_im_dirty
[2026-02-13 12:39:50] ERROR [step run_rmtools] Output is missing expected field file:///beegfs/general/mahatmav/lofar/long_baseline/pipeline/pilot/workflows/polarization-imaging.cwl#image_polarization/run_rmtools/fdf_real_dirty
[2026-02-13 12:39:50] ERROR [step run_rmtools] Output is missing expected field file:///beegfs/general/mahatmav/lofar/long_baseline/pipeline/pilot/workflows/polarization-imaging.cwl#image_polarization/run_rmtools/fdf_tot_dirty
[2026-02-13 12:39:50] ERROR [step run_rmtools] Output is missing expected field file:///beegfs/general/mahatmav/lofar/long_baseline/pipeline/pilot/workflows/polarization-imaging.cwl#image_polarization/run_rmtools/fdf_maxpi
[2026-02-13 12:39:50] ERROR [step run_rmtools] Output is missing expected field file:///beegfs/general/mahatmav/lofar/long_baseline/pipeline/pilot/workflows/polarization-imaging.cwl#image_polarization/run_rmtools/fdf_peakrm
[2026-02-13 12:39:50] ERROR [step run_rmtools] Output is missing expected field file:///beegfs/general/mahatmav/lofar/long_baseline/pipeline/pilot/workflows/polarization-imaging.cwl#image_polarization/run_rmtools/rmsynth_stdout
[2026-02-13 12:39:50] ERROR [step run_rmtools] Output is missing expected field file:///beegfs/general/mahatmav/lofar/long_baseline/pipeline/pilot/workflows/polarization-imaging.cwl#image_polarization/run_rmtools/rmsynth_stderr
[2026-02-13 12:39:50] WARNING [step run_rmtools] completed permanentFail
[2026-02-13 12:39:50] INFO [workflow ] completed permanentFail
[2026-02-13 12:39:50] WARNING Final process status is permanentFail
```

-Future steps
* Ensure pipeline runs seamlessly end to end
* Ensure the full-jones-calibrated MS is taken as input
* Think about where we might add this workflow to work with the outputs of delay-calibration, dd-calibration, and split-target in a truly end to end sense.

