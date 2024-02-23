As the LOFAR software installation and maintenance can be quite complex, we also strongly recommend the use of [Apptainer](https://apptainer.org/) (also known as Singularity) for your data processing.
Before you begin, please take some time to familiarise yourself with the following:

* **Apptainer** is the way we containerize the LOFAR software.
  That means all the LOFAR software you need is included in one Apptainer "image" which you invoke to run the pipeline.
  You do not need to build your own image, but it is useful to understand how Apptainer works: see the Apptainer [documentation](https://apptainer.org/documentation/) for more details.