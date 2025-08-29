# Goal during the Busy Week

Before the start of the busy week, LINC, Lofar Helpers and Lofar Facet Selfcal were given as pipeline inputs. This required script paths in the workflow files. Since all packages are pip installable it is much more convenient to add these packages as "package depencies" for the pipeline.

# Busy Week Results

* All three packages have been added as dependencies in `pyproject.toml`. All packages are installed along with the VLBI-cwl pipeline if `pip install .` is run in the repository root directory (e.g. in a virtual environment).
* All scripts from the dependency packages are installed and accessible to `PATH` if the VLBI pipeline is installed in this way. Users no longer need to specify the location of these scripts in an environment variable or specify them in a file path.
* In the delay calibration workflow the A-team skymodel and the RFI strategies still have to be specified by hand. These are now mandatory workflow inputs. The default files are `LINC/skymodels/A-Team.skymodel` and `LINC/rfistrategies/lofar-default.lua`, respectively.

# Future goals

* The LINC skymodels and strategies should in some way be installed and automatically available as defaults, so that the user doesn't need to specify them (the current way may cause issues for some versions of toil).
* Currently the user still has to specify the scripts in the VLBI-cwl scripts repository. These can be installed as part of the VLBI package in a similar way as is done for e.g. Lofar Facet Selfcal.
* With all additions to the pipeline during the busy week it is probably a good idea to create a new version.
* With the current rate of development it is probably a good idea to extend the current test suite.
* Maybe it makes sense to distribute the pipeline through PyPI?
* Development of the VLBI pipeline should completely move away from the gitlab server to github.