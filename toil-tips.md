### installing toil-cwl-runner with pip

To ensure your cwl and toil installations are compatible, do:

`python3.X -m pip install toil[cwl]`

instead of `python3.X -m pip install toil-cwl-runner`

### Tips
* `--tmpdir-prefix` overwrites the /tmp path. So, if you want to use the scratch space on your node or store intermediate products on scratch, you should not set this parameter in your toil command.
* If you run `toil-cwl-runner` on the Spider cluster (from SURF), it is advised to use `export TOIL_SLURM_ALLOCATE_MEM=False`, as Spider does not have strict memory allocations and because the specified memory allocations in LINC and PILOT will reserve more cores than actually required.