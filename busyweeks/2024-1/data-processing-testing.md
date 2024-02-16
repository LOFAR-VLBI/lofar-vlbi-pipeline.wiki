# Data processing: testing

## Group members

Matthijs, Mateusz, Nadia, Emmanuel, Hrishi, Emanuele, Gulay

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

The split directions workflow ran to completion.
However, the imaging target is the delay calibrator itself.
The resulting image, therefore, is the same as above and has been omitted here.

### 2: MS0735.6+7421
![66308460-d273-47c9-b859-c90a00141af0](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/9698029/92331b93-824f-4498-b0ca-5c1d47ec561c)
Delay calibrator

![2bb37c59-cc61-43e0-81b2-0658cdc41525](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/9698029/f7ca0128-92ca-4171-bdce-6f29bd2ea43d)
![4ab69aae-bfe0-468b-8b5a-89de4e9660be](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/9698029/c6ce0806-c095-40ba-83d8-af81bf52b292)
Inspection plots

### 3: P216+37
![6b06356a-7b39-4896-85a4-0e4da76d2867](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/9698029/50295d61-3a63-430e-a3c8-01288a0ac774)
delay calibration

![df99c395-05ed-4227-9f65-c3584962797b](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/9698029/f6ba86ab-5f91-44a5-9128-4d6d50a251a4)
![f1ae9224-8d1b-4b7d-8288-9a252da17ae3](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/assets/9698029/acd71e18-6864-4797-a7eb-00c46e9ab3a4)
inspection plots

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

* Issue with new A-team clipper: The workflow fails for some subbands (reported by Leah)
* `np.int` deprecation issue in facet_selfcal during self-calibration in `delay-calibration` workflow?
* Redundant A-team clipping for fields unaffected by the A-team sources.
* Some issues were discovered with `create_ms_list.py` if you use the VLBI runner scripts?
    * Missing frequencies in TGSSphase LINC calibration table not recognised.
    * The script adds LINC parameters to the VLBI input JSON.