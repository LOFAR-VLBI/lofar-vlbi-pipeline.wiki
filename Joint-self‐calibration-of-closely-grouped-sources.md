**Members:** Frits, Roland

**Goal:** Improve facet calibration in difficult directions by combining multiple sources in the visibility plane.

Details about this "source stacking approach can be found in the [previous busy week notes](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/wiki/Stacking-of-low%E2%80%90SNR-calibrators-%E2%80%90-facetselfcal).

Here we apply this to a facet of the Bootes deep field.

# Individual source self-calibration
The top source was the original target of interest and could not easily be calibrated due to not having high enough SNR on short enough time intervals. The middle source works better and the bottom source turned out to be a rather good calibrator source even without stacking.

| Cycle 1 | Cycle 9 |
|--|--|
|![image_source1_000](https://github.com/user-attachments/assets/e83ceb05-48f1-409f-8fa4-69455a514267)|![image_source1_009](https://github.com/user-attachments/assets/5c78170b-784d-4d3f-9d56-7766b97ae668)|
|![image_closest_000](https://github.com/user-attachments/assets/980cddd7-9288-4d69-9558-f24b92aace41)|![image_closest_009](https://github.com/user-attachments/assets/2b4bb867-ee7b-4a20-abd3-61b5256d39e7)|
|![image_furthest_000](https://github.com/user-attachments/assets/1fa8614b-c2de-4b0a-bac9-1eba03b8dc83)|![image_furthest_009](https://github.com/user-attachments/assets/1f62bb20-dc16-44c5-a9af-9e76dfafef35)|

# Stacked self-calibration
## dTEC solution comparison
Here we compare the dTEC solutions derived for the top source in the previous table with those derived from the stacked calibration. Solutions imrpoved notably, having greatly reduced scatter in the derived dTEC values.

### Original direction
![Screenshot from 2024-08-29 10-55-44](https://github.com/user-attachments/assets/fad2de95-1623-42b8-a44a-b8a29bf65aa9)

### Stacking three nearby sources
![Screenshot from 2024-08-29 10-56-08](https://github.com/user-attachments/assets/cd61eaca-d879-474f-b132-dea812f140d7)

## Image plane comparison
### Original
![Screenshot from 2024-08-30 11-57-12](https://github.com/user-attachments/assets/ca354169-b6ee-441f-a944-0f4c4a1833fb)


### dTEC
![Screenshot from 2024-08-30 11-57-34](https://github.com/user-attachments/assets/f147cfc7-76f2-42b6-bfc4-4ccc419f286d)

### dTEC + amp
![Screenshot from 2024-08-30 11-58-20](https://github.com/user-attachments/assets/6f380d28-46ea-43cb-bf9b-573288843cfc)
