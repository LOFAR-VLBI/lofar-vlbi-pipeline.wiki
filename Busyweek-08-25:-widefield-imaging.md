# Intermediate resolution imaging
- Go from 6"-subtracted MSes to a 1.5" image DD image with WSClean facet mode.
- Time BDA implemented

## BDA gains
Time BDA averaged to a max of 32s and frequency BDA to 390.56 kHz; both of which are set by the resolution of the solutions.

**File size reference for a single 2 MHz chunk**
| compression method | MS size | Visibilities |
|-|-|-|
|no compression | 36G | 3.19236e9 |
| time BDA | 21G| 1.6552584e9 |
| time + freq BDA | 18G | 1.325728848e9 |
|dysco | 9.6G | 2.9e9 |

**Quick imaging run times with 2 MHz deconvolution cycle 1-2**
| run | cycle time |
|-|-|
|no BDA | 2.434 hours|
|time BDA | 2.004 hours|

# Individual facet imaging

# Future developments
- Implement frequency BDA once ready.