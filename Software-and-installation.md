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
> Do not forget to check whether your data is dysco compressed!
> When you stage your data at the LTA you will get a summary of how big it will be.
> You will need 2.5 times this size in disk space.

# Software Requirements — with Apptainer

This is the recommended method to run the pipeline. You will need the following:

* An appropriate LOFAR container from: https://tikk3r.github.io/flocs/. You may use another one but be aware that there may be software compatibility issues.
  
* The lofar-vlbi github repository (master branch):
```
$ git clone https://git.astron.nl/RD/VLBI-cwl
```
* The LINC github repository:
```
$ git clone https://git.astron.nl/RD/LINC
```
* The facet self-cal github repository:
```
$ git clone https://github.com/rvweeren/lofar_facet_selfcal
```
* The lofar_helpers github repository:
```
$ git clone https://github.com/jurjen93/lofar_helpers
```


As the LOFAR software installation and maintenance can be quite complex, we also strongly recommend the use of [Apptainer](https://apptainer.org/) (also known as Singularity) for your data processing.
Before you begin, please take some time to familiarise yourself with the following:

* **Apptainer** is the way we containerize the LOFAR software.
  That means all the LOFAR software you need is included in one Apptainer "image" which you invoke to run the pipeline.
  You do not need to build your own image, but it is useful to understand how Apptainer works: see the Apptainer [documentation](https://apptainer.org/documentation/) for more details.

# Software Requirements — without Apptainer

If for some reason you are not able to use Apptainer, please contact us for instructions.