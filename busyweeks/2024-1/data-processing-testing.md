# Data processing: testing

## Group members

## Goal

Test CWL implementation of the VLBI pipeline (delay calibration & split directions) on different infrastructures & different datasets.
Also test the new A-team clipping workflow.

## Actions

The following data were processed during the busy week:

1. OJ287 (non-LoTSS field)
    * LC12_022
    * SASID: 723584 (observation date 2019-06-13)
    * calibrator: 3C196
    * Source is its own delay calibrator
    * 13 international stations
    * observation data reduced to 30 minutes
2. MS0735.6+7421 (non-LoTSS field)
    * LC10_010
    * observation date: 2018-05-23
    * calibrator 3C295
    * delay calibrator: L715678
    * 13 international stations
    * Test 30 minutes observation
3. LoTSS field P216+37
    * SASID: 726582
    * calibrator: 3C295
    * LBCS calibrator: L680082
    * 13 international stations
    * 8h observation 
4. Abell 2255 field (non-LoTSS field) 
    * LT16_005
    * SASID is L865678
    * calibrator: 3C293
    * delay calibrator: L678636
    * 15 minutes observation time

## Results

### 1: OJ287

![image (1)](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/9698029/3d54a7e4-40e3-4609-b436-2e41bcd5aefb)
Delay calibration 
![image](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/9698029/bded0a1a-1205-4c3c-923b-0adc90ffee10)
Zoomed in delay calibration
![image (3)](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/9698029/30c0ce08-ab2c-441a-a8e1-2b9a8b39c576)
inspection plots

### 2: MS0735.6+7421

![2bb37c59-cc61-43e0-81b2-0658cdc41525](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/9698029/f7ca0128-92ca-4171-bdce-6f29bd2ea43d)
![4ab69aae-bfe0-468b-8b5a-89de4e9660be](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/9698029/c6ce0806-c095-40ba-83d8-af81bf52b292)
![66308460-d273-47c9-b859-c90a00141af0](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/9698029/92331b93-824f-4498-b0ca-5c1d47ec561c)
![bc564afd-4e81-4ce8-8bda-b379d7940adb](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/9698029/989081c5-caed-49dc-9b6d-5b209f0bdc3e)
![f7e1673a-d0c2-4810-bb9c-be3602cdd11f](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/9698029/0c25d4c6-2a32-42a2-b2de-c98f0d9e0b05)

### 3: P216+37

### 4: Abell 2255

![L678636_007_cwl](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/9698029/3225499c-999c-48ee-a995-a584f43bbc10)
Delay calibrator image

![merged_selfcalcyle007ampdirDir00_polXX](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/9698029/45400bbb-7e1e-4120-bbbe-e15458ef6528)
![merged_selfcalcyle007phasedirDir00_polXX](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/9698029/d50dfcdd-08ec-4b12-a612-600f4b369e1e)
delay calibration inspection plots

![Screenshot 2024-02-15 at 09 49 36](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/9698029/414abd13-4c39-484e-a95d-de3e25369015)
Split directions image of target

![87f81f47-c8c3-4bfd-b05d-336b29817282](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/9698029/2f03c7d1-df08-44a8-97d4-3b4837011eda)
![7192586c-10ae-41fc-94ac-ed0d0db7539f](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/9698029/357e7589-b2d8-403a-801f-07f11a1cb147)
Inspection plots of target


## Leftovers