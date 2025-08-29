# Busy week August 2025 
Participants: Maaijke, Jort, Henrik, André, (Cristina, Christian)

## Infield calibraton (Jort, André, Henrik)
### 3C sources
- Jort: 3C34, 3C388
- André: 3C61.1
### Regular sources
- 4C65.1
<img width="9307" height="527" alt="image" src="https://github.com/user-attachments/assets/c82b6eca-c453-48c8-8468-c42bec97f06d" />
<img width="2086" height="1070" alt="image" src="https://github.com/user-attachments/assets/475b97b5-9a91-4fde-9aa4-19c5bc68a856" />


## Ionosphere GNSS Pre-Corrections
Test data sets:
- Good ionosphere: A2255 observation
- Bad ionosphere: ELAIS-N1 2039503
h5parm of calibrator with and without pre-correction
- check CT-fitting

## Wide-field imaging
- final inventory of the dd-cals
- flux density check
- merge solutions
- run wide-field imaging

## Standup Tuesday 26-08
### Ionosphere GNSS Pre-Corrections 
- Ionosphere and GNSS pre-corrections now a usable setting in LiLF (LBAdevel). Usable for calibrator+target. calibrator solutions are also applied to target field (for now). Splitdir still missing.
- (Cristina) checking clock-TEC separation script and compare results to TEC fitting scripts by Jort.

### LBA long baseline calibrator models -> working on 3c196 (Christian)

Small fixes:
- fix polconv.py with new DP3 

### Plan for Today
- Re-run 3C380 with pre-correction (Jort)
- Clock/TEC performance with and without pre-correction, set up automated test (Maaijke)
- Compare 15'' vs. 0.7'' flux of ten dd-cals (Henrik)
- Improve A2255 center facet (Henrik)
- 3C196 model (Christian)


## Mid Week Progress 27-08
#### Ionosphere GNSS pre-correction
<img width="1258" height="230" alt="Screenshot 2025-08-27 at 13 15 27" src="https://github.com/user-attachments/assets/dbe61c94-e83a-4857-9abc-ac3156642539" />
<img width="1319" height="250" alt="Screenshot 2025-08-27 at 13 15 36" src="https://github.com/user-attachments/assets/170dfa91-9d3b-4c9b-bd0b-812d8c7f66c8" />
<img width="1135" height="200" alt="Screenshot 2025-08-27 at 13 15 46" src="https://github.com/user-attachments/assets/8b7e5062-a2e6-42d1-94cb-f26ab262f787" />

3C196 new calibrator model - running but slow

#### A225 Wide-field imaging
- Infield cals 15'' vs 1'' flux density (decorrelation at lowest freq?)
<img width="599" height="432" alt="image" src="https://github.com/user-attachments/assets/d19046d5-18e5-4bc3-9f14-ec64f23deec3" />

- DD-cal 15'' vs 1'' flux density (large discrepancies are mostly beyond 1deg, could be smearing)
<img width="564" height="435" alt="image" src="https://github.com/user-attachments/assets/a550e2af-e780-459c-822a-985d922518b9" />

- 2.5" LBA-HBA SI-map (preliminary)
<img width="375" height="408" alt="image" src="https://github.com/user-attachments/assets/4505cae6-f67d-4032-bf5f-aa2a77913250" />
- Working on (hopefully) last final two facets
- Merged DD-solutions (primary dd-cals, secondary dd-cals, unity sols for infield cal direction)
- Meanwhile started test widefield imaging with 9 facets

### Plan for the rest of the week
A2255: start final wide-field imaging
## Standup Thursday 28-08
#### A2255 wide-field imaging (Henrik)
trying to resolve wsclean error: 
>>> Polarization 1 requested from H5Parm, but only 1 polarizations are in there.
  
#### More NenuFAR + GNSS pre-correction tests - mixed results (infield cal)
<img width="1432" height="248" alt="image" src="https://github.com/user-attachments/assets/92a377be-2fc4-40ff-afd1-4e00db0060f1" />

#### Jort/Chrisitan - power outage in Bologna :(

### Plan for Today

## Standup Friday 29-08
### C/T separation
<img width="360" height="272" alt="image" src="https://github.com/user-attachments/assets/074d028b-5e32-468a-854c-e541105d998b" />
<img width="480" height="352" alt="image" src="https://github.com/user-attachments/assets/e945131f-e4ea-49dd-83b1-cbbac444488a" />


### Wide-field imaging - running with 9 dirs 
- also running with time BDA + concatenation
- see dirty image
<img width="746" height="673" alt="image" src="https://github.com/user-attachments/assets/8299c9b4-97ae-4126-a60d-c3b8ebfd630c" />


### Plan for Today
- Final debug of CT-code
- Improved Iono GNSS model
- 3C438 source selfcal with pre-correction (if ready by then)
- Test widefield image finished?
- Document DD-cal

## Wrap-up

### Accomplished this week

#### Improved vlbi model for 3c196 (still running)
#### Implemented GNSS satellite TEC and FR pre-corrections to calibrator pipeline. 
#### A2255 wide-field image:
- flux density checks for dd-cals revealed flux density up to 25% lower. Decorrelation, smearing or resolving out flux? Does the flux density scale need to be corrected?
- decision on & merging of the solutions of the nine "final" dd-cals
- first test images of wide field LBA vlbi calibration of A2255 with full 9 calibrators
- implemented BDA for imaging - improvement to be benchmarked 
- prepared merging + widefield imaging script ---> running

#### C/T separation script finalized



### Next steps:
- A2255 widefield imaging (running)
- 3c196 calibrator model - finish self-cal
- iono pre-correction & C/T pre-correction: make C/T code pip-installable, merge into pipeline
- Processing of 3C sources (Jort and Vijay). Started on 3C123 & 3C438. Processing of 3C438 includes the ionospheric pre-corrections. 
