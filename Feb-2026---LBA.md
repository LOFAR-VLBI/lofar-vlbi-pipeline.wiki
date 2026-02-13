**Implement delaycal step for LBA**

Aim: implement steps for delay calibration in the cwl pipeline for LBA data

During the week we understood the structure of pilot and which steps needed to be modified to be used on LBA data. 
The most complicated part was to understood how cwl language works and convert the python script into cwl.

Implemented the applycal and phaseup steps, still working on source subtraction and split directions.

Successfully ran a WIP version of "process-lilf.cwl", that internally applies the solutions to multiple MS

<img width="1371" height="771" alt="immagine" src="https://github.com/user-attachments/assets/3304b199-93df-4456-957f-c04c10fa23ee" />


Next steps: * continue to work during next busy week(s), 
              with the aim to complete the implementation in <= 1 yr to be ready for commissioning observations
            * test and debug the pipeline 

**Update GNSS pre-correction**

Aims:
- Properly implement GNSS pre-correction to LiLF
- Test accuracy of new ionospheric modelling in Spinifex on cal and target fields

