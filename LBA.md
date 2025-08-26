**Team:** Henrik, Jort, Maaijke, Christian, (Cristina, André)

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
