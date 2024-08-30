**Group members: James Petley, Roland Timmerman**

Collaborators: Leah Morabito, Visweshwar Ram Marthi, Olaf Wucknitz, Sander ter Veen, Vlad Kondratiev

***

In the interest of achieving even higher angular resolutions at 144 MHz than currently possible with the International LOFAR Station, we submitted a commissioning proposal (COM20_003) to test the feasibility of performing interferometric observations using a LOFAR-uGMRT baseline. In this busy week, we focussed on the processing of the resulting data with the aim of confirming the detection of fringes on this baseline.

***

# Observations

Observations were initially taken on the 27th of May 2024. However, due to RFI issues at the uGMRT, these observations were declared to have failed. A re-observation was performed on the 2nd of July 2024 on the following targets:

* 3C 48
* PSR B0329+54
* 3C 147
* PSR B0531+21

These observations suffered from major data loss on the LOFAR side, with no international stations surviving for 3C147 and PSR B0531+21, only LV614 surviving for PSR B0329+54 and a 5.8% data loss reported for PL611 and PL612 in the 3C 48 observation. As the core suffered no data loss (only an oscillating tile for CS006HBA1), the observation was accepted.

## Observation details

Below we provide an example of the file headers of the resulting LOFAR data:

**File header**

    ANTENNA_SET HBA_DUAL
    BANDWIDTH 48.4375
    BANDWIDTH_UNIT MHz
    BF_FORMAT TAB
    BF_VERSION Cobalt2/OutputProc using DAL 3.3.2 and HDF5 1.8.12
    CLOCK_FREQUENCY 200.0
    CLOCK_FREQUENCY_UNIT MHz
    CREATE_OFFLINE_ONLINE Online
    DOC_NAME ICD 3: Beam-Formed Data
    DOC_VERSION 2.5.0
    FILEDATE 2024-07-02T05:23:07.0
    FILENAME L2042568_SAP000_B000_S0_P000_bf.h5
    FILETYPE bf
    FILTER_SELECTION HBA_110_190
    GROUPTYPE Root
    NOF_SUB_ARRAY_POINTINGS 1
    NOTES 
    OBSERVATION_END_MJD 60493.242359758224
    OBSERVATION_END_UTC 2024-07-02T05:48:59.883110285Z
    OBSERVATION_FREQUENCY_CENTER 143.84765625
    OBSERVATION_FREQUENCY_MAX 168.06640625
    OBSERVATION_FREQUENCY_MIN 119.62890625
    OBSERVATION_FREQUENCY_UNIT MHz
    OBSERVATION_ID 2042568
    OBSERVATION_NOF_BITS_PER_SAMPLE 8
    OBSERVATION_NOF_STATIONS 38
    OBSERVATION_NOF_SUB_ARRAY_POINTINGS 1
    OBSERVATION_START_MJD 60493.225
    OBSERVATION_START_UTC 2024-07-02T05:24:00.000000000Z
    OBSERVATION_STATIONS_LIST ['CS002HBA0' 'CS002HBA1' 'CS003HBA0' 'CS003HBA1' 'CS004HBA0' 'CS004HBA1'
     'CS005HBA0' 'CS005HBA1' 'CS006HBA0' 'CS006HBA1' 'CS007HBA0' 'CS007HBA1'
     'CS013HBA0' 'CS013HBA1' 'CS017HBA0' 'CS017HBA1' 'CS024HBA0' 'CS024HBA1'
     'CS026HBA0' 'CS026HBA1' 'CS028HBA0' 'CS028HBA1' 'CS030HBA0' 'CS030HBA1'
     'CS031HBA0' 'CS031HBA1' 'CS101HBA0' 'CS101HBA1' 'CS103HBA0' 'CS103HBA1'
     'CS301HBA0' 'CS301HBA1' 'CS302HBA0' 'CS302HBA1' 'CS401HBA0' 'CS401HBA1'
     'CS501HBA0' 'CS501HBA1']
    PROJECT_CONTACT 
    PROJECT_CO_I 
    PROJECT_ID COM20_003
    PROJECT_PI classified
    PROJECT_TITLE Detecting fringes between LOFAR and the uGMRT
    SYSTEM_VERSION unknown
    TARGETS ['3C48']
    TELESCOPE LOFAR
    TOTAL_INTEGRATION_TIME 1499.8831104000003
    TOTAL_INTEGRATION_TIME_UNIT s

**Beam header**

    BARYCENTERED 0
    BEAM_DIAMETER_DEC 0.0
    BEAM_DIAMETER_DEC_UNIT arcmin
    BEAM_DIAMETER_RA 0.0
    BEAM_DIAMETER_RA_UNIT arcmin
    BEAM_FREQUENCY_CENTER 121.58203125
    BEAM_FREQUENCY_CENTER_UNIT MHz
    CHANNELS_PER_SUBBAND 1
    CHANNEL_WIDTH 195312.5
    CHANNEL_WIDTH_UNIT Hz
    COMPLEX_VOLTAGE 1
    DEDISPERSION NONE
    DISPERSION_MEASURE 0.0
    DISPERSION_MEASURE_UNIT pc/cm^3
    FOLDED_DATA 0
    FOLD_PERIOD 0.0
    FOLD_PERIOD_UNIT s
    GROUPTYPE Beam
    NOF_SAMPLES 292945920
    NOF_STATIONS 1
    NOF_STOKES 1
    OBSERVATION_NOF_STOKES 4
    POINT_DEC 33.15974444444444
    POINT_DEC_UNIT deg
    POINT_OFFSET_DEC 0.0
    POINT_OFFSET_DEC_UNIT deg
    POINT_OFFSET_RA 0.0
    POINT_OFFSET_RA_UNIT deg
    POINT_RA 24.422083333333333
    POINT_RA_UNIT deg
    QUANTIZED [0]
    SAMPLING_RATE 195312.5
    SAMPLING_RATE_UNIT Hz
    SAMPLING_TIME 5.12e-06
    SAMPLING_TIME_UNIT s
    SIGNAL_SUM COHERENT
    STATIONS_LIST ['LV614HBA']
    STOKES_COMPONENTS ['Xr']
    SUBBAND_WIDTH 195312.5
    SUBBAND_WIDTH_UNIT Hz
    TARGETS ['3C48']
    TRACKING J2000

**Data header**

    DATATYPE int8
    GROUPTYPE bfData
    NOF_CHANNELS [1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1]
    NOF_SAMPLES 292945920
    NOF_SUBBANDS 20
    STOKES_COMPONENT Xr

# Description of approach

Prior to being able to confirm whether or not the detection of fringes on the LOFAR-uGMRT baseline is successful, we first need to validate our approach on a known-working baseline. For this purpose, data from the LOFAR core as well as three international stations were recorded.



# Conclusions and future outlook

