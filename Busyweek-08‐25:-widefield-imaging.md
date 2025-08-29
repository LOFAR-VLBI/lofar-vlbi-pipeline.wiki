# General flow
Before and after of only the 1" and sub-arcsecond imaging.

|before|
|-|
|<img width="800" height="600" alt="LOFAR-VLBI roadmap(4)" src="https://github.com/user-attachments/assets/8b90ca6a-65d1-40f9-98ff-241293f2744c" />|

|after|
|-|
|<img width="800" height="600" alt="LOFAR-VLBI roadmap(5)" src="https://github.com/user-attachments/assets/e52b8f55-f54a-43cb-adc4-c28f6606612a" />|



# Intermediate resolution imaging
<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/f46492e1-958f-403a-9a6f-3379d7864c8b" />

https://git.astron.nl/RD/VLBI-cwl/-/merge_requests/75

- Go from delay-corrected, 6"-subtracted MSes to a 1.5" image DD image with WSClean facet mode.
- Data is now time BDA-ed

Workflow is finished and merged.

## BDA gains
Time BDA averaged to a max of 32s and frequency BDA to 390.56 kHz; both of which are set by the resolution of the solutions.

**File size reference for a single 2 MHz chunk**
| compression method | MS size | Visibilities |
|-|-|-|
|no compression | 36G | 3.19e9 |
| time BDA | 21G| 1.66e9 |
| time + freq BDA | 18G | 1.335e9 |
|dysco | 9.6G | 2.9e9 |

**Quick imaging run times with 2 MHz deconvolution cycle 1-2**
| run | cycle time |
|-|-|
|no BDA | 2.434 hours|
|time BDA | 2.004 hours|

# Individual facet imaging
<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/3307e37e-66f5-4c8a-8fcf-c991a6cf0e29" />

https://git.astron.nl/RD/VLBI-cwl/-/merge_requests/78

- Create individual facet images of 1.5"-subtracted datasets.

Workflow is finished and merged.


# Next steps / future developments
- Benchmarking no BDA vs BDA on a proper full-scale run.
- Implement frequency BDA once ready.
- BDA for facet images either after subtract or on-the-fly before imaging.
- Astrometry and flux density scale corrections
- Final mosaicing
- Multi-epoch facet imaging for deep fields.