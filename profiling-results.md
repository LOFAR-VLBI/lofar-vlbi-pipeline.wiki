# Results for profiling of pipelines required for PILOT

The results listed below are indicative for standard HBA observations which use ~48 MHz of bandwidth, 8 hours observation time, and default averaging settings used to enable PILOT (1 sec, 64 ch/SB). The assumed antenna set includes all core and remote stations, and 15 international stations. 

Details on how the profiling was done can be found here: https://github.com/LOFAR-VLBI/profiling

Profiling has been carried out on three main systems: Spider (SURFSara), COSMA (Durham) and LOFAR-UK (Uni of Herts). Results may vary per system. Note that if resources are available, Toil will run multiple jobs at once.

Here we report:
- **Total number of CPU hours**: This indicates the overall resource requirements.
- **Maximum memory**: The maximum memory used by any individual job. 
- **Maximum number of CPUs**: The maximum number of CPUs used by any individual job. 

Toil separately tracks used core hours and the time that jobs spend waiting, but not doing anything. The actually billed hours should be the sum of these two. A high wait-to-total ratio can be an indication of an inefficient job/workflow or that jobs are waiting on big I/O tasks, for example.

# Data footprint
| Pipeline | raw output volume | products | notes |
|-|-|-|-|
| LINC calibrator | 600 MB | calibration solutions | 5 GB if raw solutions stored |
| LINC target | 5 TB | visibilities + calibration solutions |
| DDF pipeline | 600 GB | |
| PILOT delay-calibration | 8 GB | calibration solutions | 5 TB if delay solutions applied |
| PILOT dd-calibration | 300 GB | images + calibration solutions | | PILOT intermediate resolution imaging | 200 GB | image | not all producs necessarily need keeping |
| Approximate total | 6 TB | |

# Compute cost
## LINC-Calibrator

| Pipeline version/commit | Cluster | Container | CPU hours used | CPU hours waited | CPU hours billed | Maximum memory | Largest number of CPUs reserved | Wall time | Observation | Notes |
|-|-|-|-|-|-|-|-|-|-|-|
|b435632| Spider | [FLOCS 6.1.0 zen2](https://public.spider.surfsara.nl/project/lofarvwf/fsweijen/containers/flocs_v6.1.0_znver2_znver2.sif) | 14.795 | 138.602 | 153.397 | 16.37 GB | 10 | | L749280 | directioniterative solver used. See [LINC issue 84](https://git.astron.nl/RD/LINC/-/issues/84). |
|b435632| Spider | [FLOCS 6.1.1 zen2](https://public.spider.surfsara.nl/project/lofarvwf/fsweijen/containers/flocs_v6.1.1_znver2_znver2.sif) |  17.60 | 62.78 | 80.38 | 187.5 GB | 32 | 2.5h | L749280 | directioniterative solver; SSD node scratch; cwltool |
|1ccaf1c| Tryton Plus | [FLOCS 6.0.0 sandybridge](https://public.spider.surfsara.nl/project/lofarvwf/fsweijen/containers/flocs_v6.0.0_sandybridge_sandybridge.sif) | 2.915 | 12.424 | 15.339 | 3.092 GB |  | | L2027565 | NOTE: 40 subbands only |


## LINC-Target

| Pipeline version/commit | Cluster | Container | CPU hours used | CPU hours waited | CPU hours billed | Maximum memory | Largest number of CPUs reserved | Observation | Notes |
|-|-|-|-|-|-|-|-|-|-|
|b435632| Spider | [FLOCS 6.1.0 zen2](https://public.spider.surfsara.nl/project/lofarvwf/fsweijen/containers/flocs_v6.1.0_znver2_znver2.sif) | 233.936 | 1032.378 | 1266.314 | 74.11 GB | 10 | L337626 | 24kHz/2s data; directioniterative solver used. See [LINC issue 84](https://git.astron.nl/RD/LINC/-/issues/84). |
|f4d9e23| UHHPC (96-core) | [FLOCS 6.1.0 zen2 ('test')](https://public.spider.surfsara.nl/project/lofarvwf/fsweijen/containers/flocs_v6.1.0-test_znver2_znver2.sif) | 681.086 | 2246.955 | 2928.040 | 52.01 GB | 10 | L662488 | P210+32 H-ATLAS field, multi-node, full dataset. Individual node issue caused unusually long wait. |
|f4d9e23| UHHPC (64-core) | [FLOCS 6.1.0 zen2 ('test')](https://public.spider.surfsara.nl/project/lofarvwf/fsweijen/containers/flocs_v6.1.0-test_znver2_znver2.sif) | 1049.578 | 1323.678 | 2373.255 | 68.33 GB | 10 | L701783 | P192+35 H-ATLAS field, multi-node, full dataset. |

## DDF-pipeline
| Pipeline version/commit | Cluster | Container | CPU hours used | CPU hours waited | CPU hours billed | Maximum memory | Largest number of CPUs reserved | Observation | Notes |
|-|-|-|-|-|-|-|-|-|-|
|df58808| Spider | FLOCS 6.1.0-rc2 zen2 | - | - | 2152.87 | 395 GB | 32 | L846940 | CPUTime and MaxRSS from Slurm, job given 32c/386GB |

## Rapthor
| Pipeline version/commit | Cluster | Container | CPU hours used | CPU hours waited | CPU hours billed | Maximum memory | Largest number of CPUs reserved | Observation | Notes |
|-|-|-|-|-|-|-|-|-|-|
|f20b9b66| Intel(R) Xeon(R) w5-2455X (local node) | - | - | - | 1200 | - | 12 | L846940 | Rapthor was executed on a local node by Andre, who is uncertain about its scalability with more cores. |

## PILOT
### delay calibration
| Pipeline version/commit | Cluster | Container | CPU hours used | CPU hours waited | CPU hours billed | Maximum memory | Largest number of CPUs reserved | Observation | Notes |
|-|-|-|-|-|-|-|-|-|-|
|a58fba4| Spider | [FLOCS 6.1.0 zen2](https://public.spider.surfsara.nl/project/lofarvwf/fsweijen/containers/flocs_v6.1.0_znver2_znver2.sif) | 47.401 | 121.920 | 169.321 | 45.57 GB | 12 | L721962 | single science target, no auto delay cal selection |
|a58fba4| Spider | [FLOCS 6.1.0 zen2](https://public.spider.surfsara.nl/project/lofarvwf/fsweijen/containers/flocs_v6.1.0_znver2_znver2.sif) | 42.842 | 128.700 | 171.541 | 45.56 GB | 12 | L749284 | single science target, no auto delay cal selection |
|a5a91f3| UHHPC (64-core) | [FLOCS 6.1.0 zen2](https://public.spider.surfsara.nl/project/lofarvwf/fsweijen/containers/flocs_v6.1.0_znver2_znver2.sif) | 170.480 | 223.505 | 393.985 | 35.07 GB | 12 | L662484 | P210+32 H-ATLAS field, no subtract, no auto delay cal selection, multi-node, full dataset |
|cd2662b| local machine (128 CPU 500 GB RAM) | [FLOCS 6.1.0 zen2](https://public.spider.surfsara.nl/project/lofarvwf/fsweijen/containers/flocs_v6.1.0_znver2_znver2.sif) | 1432.752 | 776.901 | 2209.653 | 46.97 GB | 12 | L762475 | targeted field, with subtraction, no auto delay cal selection |

### process-ddf
| Pipeline version/commit | Cluster | Container | CPU hours used | CPU hours waited | CPU hours billed | Maximum memory | Largest number of CPUs reserved | Observation | Notes |
|-|-|-|-|-|-|-|-|-|-|
|7c0cbc9| COSMA | FLOCS 6.3.0 Sandy Bridge | 767.320 | 96.712 | 864.032 | 99.757GB | 24 | L846940 | writing to fast SSD file system (~1.4 GB/s) |

### DD-calibration
| Pipeline version/commit | Cluster | Container | CPU hours used | CPU hours waited | CPU hours billed | Maximum memory | Largest number of CPUs reserved | Observation | Notes |
|-|-|-|-|-|-|-|-|-|-|
|9492b61| Spider | [FLOCS 6.1.1 zen2](https://public.spider.surfsara.nl/project/lofarvwf/fsweijen/containers/flocs_v6.1.1_znver2_znver2.sif) | 1198.30 | 2418.67 | 3616.97 | 148.73 GB | 12 | L726710 | This run performs selection and validation |
|9492b61| Spider | [FLOCS 6.1.1 zen2](https://public.spider.surfsara.nl/project/lofarvwf/fsweijen/containers/flocs_v6.1.1_znver2_znver2.sif) | 1130.38 | 3229.45 | 4359.83 | 150.36 GB | 12 | L733079 | This run performs selection and validation |
|7c0cbc9| COSMA | FLOCS 6.3.0 Sandy Bridge | 3264.489 | 205.352 | 3469.842 | 21.606 GB | 12 | L846940 | 119 directions with selection and validation; writing to fast SSD file system (~1.4 GB/s) |


### Intermediate-resolution imaging
| Pipeline version/commit | Cluster | Container | CPU hours used | CPU hours waited | CPU hours billed | Maximum memory | Largest number of CPUs reserved | Observation | Notes |
|-|-|-|-|-|-|-|-|-|-|
|7c0cbc9| COSMA | FLOCS 6.3.0 Sandy Bridge | 853.592 | 828.859 | 1682.450 | 314.781GB | 24 | L846940 | 37 facets |

### facet subtraction
| Pipeline version/commit | Cluster | Container | CPU hours used | CPU hours waited | CPU hours billed | Maximum memory | Largest number of CPUs reserved | Observation | Notes |
|-|-|-|-|-|-|-|-|-|-|
|a2edd26| Spider | [FLOCS 6.1.0 zen2](https://public.spider.surfsara.nl/project/lofarvwf/fsweijen/containers/flocs_v6.1.0_znver2_znver2.sif) | 2654.72 | 1018.91 | 3673.62 | 119.20 GB | 8 | L816272 | This dataset was averaged to 2sec, so there was less data |
|f16d13f| Spider | [FLOCS 6.1.1 zen2](https://public.spider.surfsara.nl/project/lofarvwf/fsweijen/containers/flocs_v6.1.1_znver2_znver2.sif) | 3179.37 | 4607.34 | 7786.71 | 174.22 GB | 8 | L726710 | EDFN dataset |


# Hardware
## COSMA
8 nodes

|CPU|RAM|
|---|---|
|Intel Xeon Gold 6430 32-core/64-thread | 2TB|

## Spider
|CPU|RAM|
|---|---|
|AMD EPYC 7702P 64-core | 1TB|
|AMD EPYC 9754 128-core | 1.5TB|

## LOFAR-UK (UHHPC)
|CPU|RAM|
|---|---|
| Xeons (Gold 6130) 32-core | 192GB |
| AMD EPYC 7452 64-core | 256GB |
| AMD EPYC 7452 96-core | 256GB |


