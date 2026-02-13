LBA working group members: Nadia Biava, Jort Boxelaar, Henrik Edler, Maaijke Mevius

## Implement delaycal step for LBA

### Aims
- Implement steps for delay calibration in the cwl pipeline for LBA data

During the week we understood the structure of pilot and which steps needed to be modified to be used on LBA data. 
The most complicated part was to understood how cwl language works and convert the python script into cwl.

Implemented the applycal and phaseup steps, still working on source subtraction and split directions.

Successfully ran a WIP version of "process-lilf.cwl", that internally applies the solutions to multiple MS

<img width="2250" height="700" alt="immagine" src="https://github.com/user-attachments/assets/3304b199-93df-4456-957f-c04c10fa23ee" />

## Update GNSS pre-correction

### Aims:
- Properly implement GNSS pre-correction to LiLF
- Test accuracy of new ionospheric modelling in Spinifex on cal and target fields

### Implementation
The pre-correction strategy is now implemented into LiLF for both the target and calibrator field (See [LiLF](https://github.com/revoltek/LiLF/tree/pretec-test)). At the start of the calibrator pipeline, TEC (obtained from GPS data and modelled by Spinifex) scalar-phase is corrected for.  All calibration solutions are found on top of this. 
For the target, we transfer solutions to the target field. Since these solutions are on top of TEC pre corrections, we have to, in theory, apply the calibrator GPS TEC and the *difference* between the calibrator field TEC and target field TEC. This is equivalent to only applying the target field GPS TEC.  
<img width="1125" height="411" alt="Screenshot 2026-02-13 at 14 00 41" src="https://github.com/user-attachments/assets/233166fc-f64e-494b-8e1f-2a76f85d16b9" />

### Ionospheric modelling

<img width="440" height="330" alt="Image" src="https://github.com/user-attachments/assets/ceacc929-993f-4c8b-9d03-35af51afe31e" />
<img width="440" height="330" alt="Image" src="https://github.com/user-attachments/assets/20d7c791-ddad-4968-b550-ad8dd602c5ed" />
<img width="440" height="330" alt="Image" src="https://github.com/user-attachments/assets/26ea4c08-b066-4f5e-8f4b-ecabdc7c10c4" />
<img width="440" height="330" alt="Image" src="https://github.com/user-attachments/assets/ebf7293d-84c9-4bc1-8542-60710887285a" />
<img width="440" height="330" alt="Image" src="https://github.com/user-attachments/assets/33cc5d96-28a4-4f13-b08b-3eb52a0de2e0" />
<img width="440" height="330" alt="Image" src="https://github.com/user-attachments/assets/4cc05b2c-0b89-47e1-8471-f6cf8a8b72ee" />
<img width="440" height="330" alt="Image" src="https://github.com/user-attachments/assets/2ba6afbe-114e-46db-baa9-2af77092cadf" />
<img width="440" height="330" alt="Image" src="https://github.com/user-attachments/assets/8a8b6147-27c1-4fe1-ba1a-32b1ea134e70" />
<img width="440" height="330" alt="Image" src="https://github.com/user-attachments/assets/8d03b858-8b24-4126-99f1-2e163f3e9826" />
<img width="440" height="330" alt="Image" src="https://github.com/user-attachments/assets/583b93ff-a036-41e9-a9bb-b5db0e02eb68" />


## Future Plans

### CWL next steps 
- Continue to work during next busy week(s), 
with the aim to complete the implementation in <= 1 yr to be ready for commissioning observations
- Test and debug the pipeline 

### Continue work on ionospheric modelling
THe LBA calibration data provides new insights in where the GNSS model fails. THis is not only useful for LBA calibration but will also help all other users of Farday rotation models (specifically for  polarization work )
### LBA VLBI wide field: Serious test case

we have deep field data of the ELAIS-N1 field (120 hrs). The dutch array is almost finished processing. We are putting everything in place to asses the feasibility of long baseline science for this field. Since the data was taken in 2024, we expect very bad ionospheric conditions. Therefore we choose a bright in-field calibrator: NVSS J161507+554540 (L331142) with flux density of ~2 Jy at 50 MHz

<img width="700" height="700" alt="Deep field" src="https://github.com/user-attachments/assets/b9838a19-d8b6-401b-82dd-8836fbdad2c1" title="15 arcsec image of ELAIS-N1 at 50 MHz. with rms at the centre of ~400 uJy. The bright source in the bottom left is our in-field calibrator."/>

15 arcsec image of ELAIS-N1 at 50 MHz. with rms at the centre of ~500 uJy. The bright source in the bottom left is our in-field calibrator.

