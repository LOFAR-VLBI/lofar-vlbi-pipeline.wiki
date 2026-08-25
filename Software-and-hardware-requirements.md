# Hardware Requirements

The pipeline is implemented in the [Common Workflow Language]() (CWL) framework.
It is designed to run non-interactively on a cluster via submission to a job queue.
The pipeline has been tested on the following compute node types:

|CPU|RAM|
|---|---|
|AMD EPYC 7702P 64-core | 1TB|
|AMD EPYC 9754 128-core | 1.5TB|
| Xeons (Gold 6130) 32-core | 192GB |
| AMD EPYC 7452 64-core | 256GB |
| AMD EPYC 7452 96-core | 256GB |

For basic pipeline profiling, please see our [profiling page](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/wiki/profiling-results).
While the configuration can be adapted to your particular cluster specifications, we recommend for postage stamp imaging at least 32 cores and 192 GB RAM. For wide-field imaging, you will need an HPC system with multiple nodes, as on a single node it will require a too long wall-time for the imaging part (see de Jong et al. 2025). A larger number of cores across nodes will help reduce the runtime of the pipeline.

The total data volume will reach up to 20 TB during processing (twice lower for postage stamp imaging), which is 5 times larger than that of the raw dataset downloaded from the LTA (see our page on [downloading data](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/wiki/download)). The final data volume of the fully calibrated MeasurementSets for wide-field imaging vary between 7 and 12 TB, depending on the number and sizes of the facet polygons.
These numbers assume the use of [dysco compression](https://github.com/aroffringa/dysco) ([A. Offringa (2016)](https://www.aanda.org/articles/aa/full_html/2016/11/aa29565-16/aa29565-16.html)).

> [!Note]
> Do not forget to check whether your data is dysco compressed! You can see this on the LTA by selecting Averaging Pipeline, clicking the All Dataproducts column, and looking for DyscoStorage Manager in the last column of the Interferometric Data page.
> When you stage your data at the LTA you will get a summary of how big it will be.
> You will need 2.5 times this size in disk space.

# Software Requirements

The recommended way to run the pipeline is with singularity/apptainer. Please see the [singularity](singularity) page for more information and what you need to download. It is strongly recommended to use the latest FLoCS containers, which you can download [here](https://public.spider.surfsara.nl/project/lofarvwf/fsweijen/containers/). These contain all the relevant software.

You will need a way to run the CWL workflows, either [cwltool](https://pypi.org/project/cwltool/) or [toil-cwl-runner](https://pypi.org/project/toil-cwl-runner/). They are installable using `pip` but please see their webpages for more information. 

In addition, you will need the following github repostitories for running LINC and the DDF pipeline before running PILOT:
* [https://github.com/LOFAR-VLBI/pilot](https://github.com/LOFAR-VLBI/pilot)
* [https://git.astron.nl/RD/LINC](https://git.astron.nl/RD/LINC)
* [https://github.com/mhardcastle/ddf-pipeline](https://github.com/mhardcastle/ddf-pipeline) if performing wide-field imaging (see the [Pipeline Philosophy](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/wiki/Pipeline-philosophy))

