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


## Creating Complex Voltages

Each observation is stored in `HDF5` files with voltages split across 4 files per subband. `S0, S1, S2, S3` correspond to `X_real, X_imag, Y_real, Y_imag` respectively. The `.h5` files each have a corresponding `.raw` file which contains the data. Annoyingly, one needs to be in the same directory as the `.raw` file in order to open it using the `h5py` package. 

The data can be read in relatively easily using functions like the following:

```python

def get_data(file, path, beam, pol):
    '''Return a h5py dataset object for the given beam and polarization.'''
    cdir = os.getcwd()
    os.chdir(path)
    data = file['SUB_ARRAY_POINTING_000/BEAM_{}/STOKES_{}'.format(beam, pol)]
    os.chdir(cdir)
    return data

def get_array(dataset, path, tmin, tmax, sr):
    '''Return the array of data for the given time range.'''
    cdir = os.getcwd()
    os.chdir(path)
    start = int(tmin * sr) 
    end = int(tmax * sr)
    dset = dataset[start:end]
    os.chdir(cdir)
    return dset
```

Once we have read an `S0` and `S1` dataset, we can combine them to form complex voltages. This can be done using the following function:

```python
def get_complex(S0, S1):
    '''Return the complex voltage from the real and imaginary parts.'''
    return S0 + 1j * S1
```

## Geometric delays

The geometric delays between stations are determined using the [PyCALC11](https://github.com/aelanman/pycalc11) package.

```python
from pycalc11 import Calc
from astropy import coordinates as c
from astropy import units as u
from astropy.time import Time, TimeDelta

def geometric_delay(ants, time, duration, ra, dec, int_time):
    start_time = Time(time, format="isot", scale='utc')
    duration_min = duration/60

    site_locs = [c.EarthLocation.from_geocentric(*nm, unit=u.m) for nm in ants.values()]
    
    source_coords = c.SkyCoord(ra=[ra], dec=[dec], unit='deg', frame='icrs')
    
    ci = Calc(station_names=list(ants.keys()), station_coords=site_locs, source_coords=source_coords, start_time=start_time, duration_min=duration_min)
    
    ci.run_driver()
    
    sample_times = np.arange(start_time, start_time+TimeDelta(duration*u.s), TimeDelta(int_time*u.s))
    
    delays = np.zeros((len(ants), len(sample_times)))
    
    for idx, sample_time in enumerate(sample_times):
        delays[:, idx] = ci.interpolate_delays(sample_time)[0].T
    return delays
```

This results in the following delays for our 3C 48 observation:

![image](https://github.com/user-attachments/assets/2917fbaa-3df4-44ff-855c-e3dbde5b73c5)

Additionally, we simulated a full 24-hour run for comparison:

![image](https://github.com/user-attachments/assets/59e9f928-ba4f-4a0a-9b68-68edafb3bdb5)

## Cross-correlation

The cross-correlation approaches we took so far seemed to be unsuccessful. We are not sure whether this is due to geometric time delay or phase frequency changes that we are not controlling for. 

At this point the data has the form of a 2-d array of complex floats with dimensions `n_samples x n_channels`. I tried correlating channel by channel through several different approaches.

```python
def cross_correlate(data1, data2):
    '''Return the cross-correlation of two datasets.'''
    return scipy.signal.correlate(data1, data2, mode='full')

def fft_cross_correlation(data1, data2):
    '''Use scipy.fft to perform a cross correlation.'''
    fft_1 = fft.fft(data1)
    fft_2 = fft.fft(data2)

    return fft.ifft(fft_1 * np.conj(fft_2))

def simple_cross_correlation(data1, data2):
    '''Simply multiply the two complex voltages and return the result.'''
    return data1 * np.conj(data2)


def FX_cross_correlation(data1, data2):
    '''Perform a cross correlation using the FX correlator.
    Take 1 second intervals'''
    n = len(data1)
    samples = sr 
    n = (n // samples)
    n = int(n)


    cross_power_spectrum = np.zeros(n, dtype = np.complex128)
    lags = []
    for i in range(n):
        seg1 = data1[int(i*samples):int((i+1)*samples)]
        seg2 = data2[int(i*samples):int((i+1)*samples)]

        nchan = 1024

        nint = int(np.floor(len(seg1) / nchan))
        cout1 = fft.fftshift(fft.fft(seg1[:nint * nchan].reshape(nint, nchan, -1), axis = 1), axes = 1)
        cout2 = fft.fftshift(fft.fft(seg2[:nint * nchan].reshape(nint, nchan, -1), axis = 1), axes = 1)


        cross = cout1 * np.conj(cout2)

        # Remove third dimension
        cross = cross.reshape(-1, nchan)

        cross_power_spectrum[i] = np.mean(cross)


    return cross_power_spectrum
```

None of these functions seemed to produce adequate results. The first three required downsampling afterwards and the final approach includes downsampling as part of the process. 

In every case, the processing of two-minutes from one subband took between 1 and 2 minutes. Processing time is not a major issue. 

## Results

The best results for a correlation between Poland and Latvia stations are shown below. 

![phases_image](https://github.com/user-attachments/assets/939b9129-7384-47ea-bde9-04761e759b2b)

![amplitudes_image](https://github.com/user-attachments/assets/a0a98dc9-11fa-44ba-a933-b93b6ea2c940)

There is clearly some sort of signal here but it does not move smoothly with frequency or time so there is definitely something wrong.

Additionally, FFTing the resulting visibilities does not result in any peak being revealed in delay/rate.

![vis_angle](https://github.com/user-attachments/assets/5ded48d0-6b33-4111-bb2b-be9421618f93)

![vis_fft](https://github.com/user-attachments/assets/d8da8385-f576-4461-9602-a0a842f0bb65)

# Conclusions and future outlook

We consider two possibilities to be realistic:

* Our code is functional but the signal on 3C 48 is too weak to clearly show above the noise
* The code is defective, resulting in the fringes not appearing even though they should

We will continue to work on this in the near future along with our collaborators to further investigate the issues we run into and hope to then be able to move on to confirm the detection of fringes on the LOFAR-uGMRT baseline.