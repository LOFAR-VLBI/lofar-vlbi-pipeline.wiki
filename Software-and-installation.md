# Hardware Requirements

The pipeline is implemented in the [Common Workflow Language]() (CWL) framework.
It is designed to run non-interactively on a cluster via submission to a job queue.
The pipeline has been tested on the following type of computing node:

* 2 socket x 16 core (32 threads) 2.10 GHz
* 192 GB RAM
* FDR Infiniband
* 100 TB disk space

For basic pipeline profiling, please see Appendix A in [Morabito et al. (2022)](https://ui.adsabs.harvard.edu/abs/2022A%26A...658A...1M/abstract).
While the configuration can be adapted to your particular cluster specifications, we recommend at least 32 cores and 192 GB RAM.
Larger number of cores will help reduce the runtime of the pipeline.

The total data volume will reach about 2.5 times that of the raw dataset downloaded from the [LTA](https://lta.lofar.eu/).
If the data is [dysco compressed](https://github.com/aroffringa/dysco) ([A. Offringa (2016)](https://www.aanda.org/articles/aa/full_html/2016/11/aa29565-16/aa29565-16.html)), it will be between 4–6 TB (depending on the number of international stations participating) meaning you will need 10–15 TB available.
A pre-dysco compression dataset will be around 20 TB and you will need about 50 TB of available disk space.

> [!Note]
> Do not forget to check whether your data is dysco compressed! You can see this on the LTA by selecting Averaging Pipeline, clicking the All Dataproducts column, and looking for DyscoStorage Manager in the last column of the Interferometric Data page.
> When you stage your data at the LTA you will get a summary of how big it will be.
> You will need 2.5 times this size in disk space.

# Software Requirements

The recommended way to run the pipeline is with singularity/apptainer. Please see the [singularity](singularity) page for more information and what you need to download.

You will also need a way to run the CWL workflows, either [cwltool](https://pypi.org/project/cwltool/) or [toil-cwl-runner](https://pypi.org/project/toil-cwl-runner/). They are installable using `pip` but please see their webpages for more information. 

In addition, you will need the following github repostitories:
* [https://github.com/LOFAR-VLBI/pilot](https://github.com/LOFAR-VLBI/pilot)
* [https://git.astron.nl/RD/LINC](https://git.astron.nl/RD/LINC)
* [https://github.com/rvweeren/lofar_facet_selfcal](https://github.com/rvweeren/lofar_facet_selfcal)
* [https://github.com/jurjen93/lofar_helpers](https://github.com/jurjen93/lofar_helpers)
* [https://github.com/tikk3r/flocs/](https://github.com/tikk3r/flocs)
* [https://github.com/mhardcastle/ddf-pipeline](https://github.com/mhardcastle/ddf-pipeline) if using wide-field mode (see the [Pipeline Philosophy](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/wiki/Pipeline-philosophy))

We recommend that you install these in a single software directory, to make referencing their location easier when using singularity/apptainer. For example, the set of commands below creates a software directory in your home directory and clones the repositories inside it:
  
```
cd ${HOME}
mkdir Software
cd Software
git clone https://github.com/LOFAR-VLBI/pilot
git clone https://git.astron.nl/RD/LINC
git clone https://github.com/rvweeren/lofar_facet_selfcal
git clone https://github.com/jurjen93/lofar_helpers
git clone https://github.com/tikk3r/flocs
```
