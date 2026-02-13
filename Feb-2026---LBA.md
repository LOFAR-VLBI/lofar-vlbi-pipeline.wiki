LBA working group members: Nadia Biava, Jort Boxelaar, Henrik Edler, Maaijke Mevius

## Implement delaycal step for LBA

Aim: implement steps for delay calibration in the cwl pipeline for LBA data

During the week we understood the structure of pilot and which steps needed to be modified to be used on LBA data. 
The most complicated part was to understood how cwl language works and convert the python script into cwl.

Implemented the applycal and phaseup steps, still working on source subtraction and split directions.

Successfully ran a WIP version of "process-lilf.cwl", that internally applies the solutions to multiple MS

<img width="2250" height="700" alt="immagine" src="https://github.com/user-attachments/assets/3304b199-93df-4456-957f-c04c10fa23ee" />


Next steps: 
* continue to work during next busy week(s), 
with the aim to complete the implementation in <= 1 yr to be ready for commissioning observations
* test and debug the pipeline 

## Update GNSS pre-correction

Aims:
- Properly implement GNSS pre-correction to LiLF
- Test accuracy of new ionospheric modelling in Spinifex on cal and target fields

**Update GNSS pre-correction**

Aims:
- Properly implement GNSS pre-correction to LiLF
- Test accuracy of new ionospheric modelling in Spinifex on cal and target fields

The pre-correction strategy is now implemented into LiLF for both the target and calibrator field. At the start of the calibrator pipeline, TEC (obtained from GPS data and modelled by Spinifex) scalar-phase is corrected for.  All calibration solutions are found on top of this. 
For the target, we transfer solutions to the target field. Since these solutions are on top of TEC pre corrections, we have to, in theory, apply the calibrator GPS TEC and the *difference* between the calibrator field TEC and target field TEC. This is equivalent to only applying the target field GPS TEC.  
<img width="1125" height="411" alt="Screenshot 2026-02-13 at 14 00 41" src="https://github.com/user-attachments/assets/233166fc-f64e-494b-8e1f-2a76f85d16b9" />


