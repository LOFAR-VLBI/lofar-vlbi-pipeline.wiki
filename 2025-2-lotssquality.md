Some notes (Tuesday)

Front end needs to

- Identify which type of file (npz, h5)
- Identify date / basic metadata (SAS no if available) in standard dictionary format TBD, type of object/observation if available,
  number of polarizations (i.e. solutions wrt Stokes I or separately for X/Y)
- Return list of antennas (in order of antenna columns in data arrays)
- Type of delay solution: none, applied to phases, applied to phases and with TEC values
- If solution weights are available **and not all the same (seem to be all 1 in the h5 files from LINC)**
- Number of directions
- Then return if available (some standard Null if not)
     * dictionary of metadata
     * array of phases as function of (time,channel,antenna,direction) (polarization if available)
     * similar array of amplitudes
     * array of solution weights as function of (time, antenna, direction) (polarization if available)
     * whether solution is stokes I or (X,Y)
     * TEC solution as function of (time, antenna, direction)




Some thoughts on the cal_solutions.h5:

- From LINC, so no international stations (present in array but no solutions)
- Weights are all 1 (so not much use)
- Difference between TGSSscalarphase and TGSSscalarphase_final is apparently that the first is after sc to TGSS model, _final is after one iteration using the image from the former
- cal_solutions.h5 looks pretty disastrous from the RS antennas - phase on each channel is OK but large apparent delay variations with time (not sure if this is a feature?)

Code for examining h5 file contents:

<pre>
import h5py

# Open the HDF5 file in read mode
with h5py.File('LoTSS-solutions/cal_solutions.h5', 'r') as f:
    print(f.keys())

    # Function to print dataset details
    def print_dataset_info(group_name, group):
        print(f"\n--- Contents of '{group_name}' ---")
        for key in group.keys():
            item = group[key]
            if isinstance(item, h5py.Dataset):  # If it's a dataset
                print(f"Dataset '{key}': Shape = {item.shape}, Type = {item.dtype}")
                print(f"First few values:\n{item[:5]}\n")
            elif isinstance(item, h5py.Group):  # If it's another group
                print(f"Group '{key}' (contains nested datasets)")

    # Print details of 'calibrator' group
    print_dataset_info('calibrator', f['calibrator'])

    # Print details of 'target' group
    print_dataset_info('target', f['target'])
</pre>

The code belows shows all the available levels of the datasets of the h5 file:
<pre>
import h5py

# Open the HDF5 file in read mode
with h5py.File('LoTSS-solutions/cal_solutions.h5', 'r') as f:
    print("Top-level keys:", list(f.keys()))

    def print_dataset_info(name, obj):
        """Recursively prints details of datasets, including nested ones."""
        if isinstance(obj, h5py.Dataset):  # If it's a dataset
            print(f"\nDataset '{name}': Shape = {obj.shape}, Type = {obj.dtype}")
            print(f"First few values:\n{obj[:5]}\n")
        elif isinstance(obj, h5py.Group):  # If it's a group, explore further
            print(f"\nGroup '{name}': (Contains nested datasets or subgroups)")
            for key in obj.keys():
                print_dataset_info(f"{name}/{key}", obj[key])  # Recursive call

    # Print details of 'calibrator' group
    print("\n--- Exploring 'calibrator' Group ---")
    print_dataset_info('calibrator', f['calibrator'])

    # Print details of 'target' group
    print("\n--- Exploring 'target' Group ---")
    print_dataset_info('target', f['target'])

</pre>

Having looked all the way through, and bearing in mind that none of the LBCS metrics work for the h5 file (no dual-polarization solutions or weights anywhere) I think we need a metric which says "the following represents a bad solution". (I don't necessarily think it's a bad solution because the phase goes round fast, but mainly because (i) the delay [phase slope with frequency] changes very fast, and (ii) the phase slope with frequency at most times is so unsmooth, so the statistic should probably mainly reflect that).

![Screenshot from 2025-02-04 11-34-37](https://github.com/user-attachments/assets/a5a725b6-cc40-47de-85c6-07b3c0e29a7a)

I tried to express this by fitting delays (constant phase + clock delay + dispersive delay) to each row of the image:

<pre>
def fit_freq (freq, data):
    popt,pcov = curve_fit(phase_fn,freq,data)
    return popt,phase_fn (freq, popt[0],popt[1],popt[2])

test3 = np.zeros(test2.shape)
coeffs = np.zeros((test2.shape[0],3))
for i in range(test3.shape[0]):
    if not i%100:
        print(i)
    coeffs[i],test3[i,60] = fit_freq (testf,test2[i,60])

</pre>
and then one might be able to use the mean change in the third coefficient as a quality indicator (i.e. how does the curvature of the values in each row change as you go up). But I think that we anyway need some good h5 files to see if this is any use.

![thing](https://github.com/user-attachments/assets/e15a8c1a-ac59-433a-a91e-273823930614)
![lotss_rms](https://github.com/user-attachments/assets/fc531464-28a5-412a-9bd3-963fd31bf9ca)

RMS of the LoTSS images.


---- added Wednesday pm (Neal, unfortunately teaching all Thursday) ---

Managed to get some "good" (solutions from low-rms observations in Tim catalogue) and "bad" ones. Some difficulties: (i) rclone hangs on >50% of downloads; (ii) appear to be two types, one with very few channels and TGSSphase solutions, and one with lots of channels and TGSSscalarphase (done with stokes I). Following plot is the random selection (L7* and L8* are "bad")

No obvious answer - finding a metric to make L755093 "bad" is possible, but not the others when compared to L2031740. (L2023537 is a TGSSphase one).

Marcin on Thursday:

I searched for good solutions and have found only h5 files with TGSSphase solutions (i.e. concatenated into about 2MHz frequency bins). Most of them are 8 hour observations, lower declination targets are 4 hour observations.

I have not found h5 files for observations scheduled before cycle 10 (and a few observations after cycle 10 were also missing).

|  one | two | three |
| ---- | --- | --- |
| ![6](https://github.com/user-attachments/assets/53ecd51e-bebb-4be5-9bc4-9d8978d2087a) | ![5](https://github.com/user-attachments/assets/469e175d-65c3-4526-bdf6-32984410b172) |![4](https://github.com/user-attachments/assets/b5aa6f40-4e4c-493e-9445-d02986189984)|
| ![3](https://github.com/user-attachments/assets/a3d9ae3a-2617-43e7-990e-2229ec6beeaf) | ![2](https://github.com/user-attachments/assets/64a5d8e9-4d53-4842-acf0-eed7bb6bded4) | ![1](https://github.com/user-attachments/assets/031f9b48-4424-43d3-bd52-3fc700904e54)|
| ![cal2019219](https://github.com/user-attachments/assets/6929b84e-5171-49be-aa59-9a085586efca)
 |  |  |


| Table ID | Eyeball evaluation | M1 | M2 |
| -------- | ------------------ | ------------ | ------ |
| L661210 | Good | 0.20 | 0.12 |
| L798364 | Good | 0.08 | 0.07 |
| L2023537 | Usable | 0.17 | 0.15 |
| L2019040 | Good in parts, else borderline | 0.13 | 0.12 |
| L793660 | Usable | 0.19| 0.14 |
| L880032 | Bad | 0.42 | 0.43 |
| L2031726 | Bad | 0.33 | 0.28 |
| L2019219 | Bad | 0.36 | 0.28 |

Some thoughts/notes:
* Things identified as "bad" by eye do not show significant X-Y differences - so solutions are not random noise, they are highly variable but consistently so in both polarizations. So the phases appear to be being followed properly in each 2-MHz channel, they are just going around very fast. Very fast = fast enough for there to be >1 rad variations at given times between each channel, hence producing random glitches in any 100-kHz channelized data they are applied to. (And if the RS phases are like this, the international stations are guaranteed hopeless).
* Metric 1 (M1): for RS310 between 160-200 minutes in: np.mean(np.abs(np.gradient(np.unwrap(phase on middle channel)))). Unduly penalises 661210 for a small bad bit in the middle.
* M2: as M1, but median instead of mean

* Do we need to add the antenna names to the table id? Sometimes solutions look better for different antennas, e.g. in L880032 [Yes - we should do for each antenna and with some idea of whether it is bad all the way through, and with middle channel vs. all channels]
|   |  |
| ---- | --- |
| ![rs305hba_880032](https://github.com/user-attachments/assets/c00b28d2-6cde-40a0-b922-f05deefb4b3b) | ![rs503hba_880032](https://github.com/user-attachments/assets/096bd049-ee5a-4593-93e0-cd1148e78046) |
* I downloaded three h5 files for poor quality images and two of them had only one polarization. One with good TGSSphase_final instead of TGSSphase solutions.

next steps:

* continue metric / list against times/antennas
* (few small issues, TGSSphase/TGSSphase_final; 25% 488-channel, 75% 24-channel)
* generate instruction (do not proceed further; proceed without some antennas; proceed for some timerange; proceed)
* consult Michiel about all the above
* (discuss anomalies - different download/format problems)