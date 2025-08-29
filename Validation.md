**Group members:** Roland Timmerman, Jurjen de Jong, Jonny Pierce, Frits Sweijen

***

# Aims

For a end-to-end non-interactive run of the VLBI pipeline, the calibration output needs to be automatically evaluated. This way, problematic results can be caught before they are provided to the user, and possible dealt with.

Validation needs to be performed on both the calibration solutions and the image, both for the in-field (delay) calibration and the direction-dependent calibration.

# Solution validation

The desired output of this step is a stop/continue. To derive at this recommendation, there is a natural hierarchy of metrics. The stop/continue is based on a numerical quality metric. This metric is based on the quality of each individual calibration step. This metric per step is in turn based on the quality metric for each separate station, and the quality metric per station depends on all of the solutions as a function of time and frequency.

We agreed to define the quality metrics such that values above 0.5 are considered acceptable, and values below 0.5 should be rejected. The quality metric per step is determined as the lowest quality metric per station, and in turn the overall quality metric is determined by the lowest quality metric per step.

The code can be accessed here: https://git.astron.nl/RD/VLBI-cwl/-/blob/ddcal_validation/scripts/validate_lofar_sols.py

## Metrics

### Phase solutions 

The ancient wisdom of assessing solutions is "if you can follow the trend by eye, it's probably okay". In the spirit of this, our initial idea was to quantify how well neighboring calibration solutions correlate. We took the difference between solutions along both the time and frequency axes and measured the standard deviation on these differences. Tests showed that this is very capable of detecting generally noisy solutions, but also that this strategy has a fundamental weakness. During the derivation of the calibration solutions, a smoothness constraint is applied along the frequency axis. This can improve the signal-to-noise ratio per solution, but it is also possible to over-smooth the solutions. If the smoothness constraint approaches the scale at which phase wraps occur, the solving breaks down and results in completely invalid solutions. Unfortunately, the same wide smoothness constraint forces the differences between channels to be minor, fooling the difference-based metric.

As an alternative metric, we investigated to what extent it is possible to separate the solutions into a real trend + variations on top of that trend. This is naturally immune to the resolution of the h5, and oversmoothing will also stand out as the solutions don't follow a smooth trend if this happens. This strategy proved much more effective at detecting problematic calibration solutions.

In detail, the strategy starts by taking the difference of the phase solutions along the frequency axis for every time slot and every station (from now on implicit, unless otherwise stated). The average of this gives an initial estimate for how fast the phases wrap along the frequency axis. After subtracting this from the phase solutions, all local variations remain in addition to a parabolic trend due to the fact that the ionosphere causes the phases to wrap faster towards lower frequencies. This parabolic term is then also subtracted from the phases through least-squares fitting. We attempted more direct methods like trying to estimate a second-derivative, but this is not robust enough. The least-squares fitting starts by obtaining initial guesses from the value of the phases in the center of the bandwidth and the curvature by brute-force attempting values within a wide-but-reasonable range. These initial guesses are then provided to the least-squares routine which find the best parabola through the solutions. Some special measures were taken to make sure that the fitting works well with phase-values, which wrap around from -pi to pi. With the parabola fit removed as well, the noise is estimated simply as the standard deviation on the remaing phase solutions.

By applying this method to around 10 different in-field calibrators, we mapped out what acceptable and unacceptable noise levels are. We find that the clearest separation can be obtained by applying a threshold of 45 degrees at the 90th percentile of noise as a function of time. To map this to a quality metric between 0 and 1, we map the noise level to a sigmoid curve with a threshold of 45 degrees and a "scale" of 10 degrees.

Here, we show the breakdown for a particular station, starting with the original phase solutions:
<img width="960" height="720" alt="phases" src="https://github.com/user-attachments/assets/4dd29c3c-b90c-4e22-9b42-03a3038e352f" />

After subtracting the first-order phase-wrapping trend, the following remains:
<img width="960" height="720" alt="phases_desloped" src="https://github.com/user-attachments/assets/6225b933-88ba-4aa0-87ad-c6865519337b" />

Next, we subtract the parabolic shape and are left with only the noise on the solutions. In this case, this clearly reveals that the solutions are the start of the observation are of poor quality:
<img width="960" height="720" alt="phases_desloped2" src="https://github.com/user-attachments/assets/8697d34b-5565-4274-a276-16b4159ead7a" />

Finally, we can map these values to a quality metric between 0 and 1 and obtain:
<img width="1200" height="760" alt="Q" src="https://github.com/user-attachments/assets/64ff7d48-89e8-4666-9a81-d567745c6217" />

## Amplitude solutions

When assessing amplitude solutions, we typically check on the 'noisiness' and if the solutions are not 'too low' or 'too high'.
We came up with a simple metric that returns the standard deviation on the solutions and the percentage of amplitude solutions that is below 0.67 and above 1.5. The final score is (1-std) * (offset_amp_perc), which is a score between 0 and 1. By testing this on 25 observations with various ionospheres from ELAIS, we settled on a threshold of 0.7, where a score below this threshold results in rejection.

# Image validation

For image validation we have set thresholds on combinations of the RMS, dynamic range, peak flux, and neural network score that inspects image quality.
The current thresholds are
`mask = ~((df.Dyn_range > 0.04) |`
                   `((df.NN_score>0.5) & (df.Peak_flux<0.03)) |`
                   `((df.Dyn_range/df.Peak_flux>1) & (df.Peak_flux<0.01)) |`
                   `(df.Dyn_range/df.Peak_flux>5) |`
                   `(df.Peak_flux/df.RMS<100))`.
We have tested this on data from ELAIS, Bootes, and EDFN. The results match with our expectations. This selection is currently only being used for DD-calibration, since the neural network model is trained on DD selfcal images.

We have implemented the validation code in the DD-calibration workflow.

## Sample of "accept" and "reject" images for reference

Accept

<img width="250" height="225" alt="ILTJ161623 36+545738 6" src="https://github.com/user-attachments/assets/de33fc60-d576-47e6-83d4-3f64558e2d3e" />

<img width="250" height="225" alt="ILTJ161212 29+552303 8" src="https://github.com/user-attachments/assets/868fff40-a23b-46fd-b6c3-a2320a0c8008" />

<img width="250" height="225" alt="ILTJ160744 80+554841 2" src="https://github.com/user-attachments/assets/036ac44b-ec10-4a83-82b1-0fb9c16e5466" />

<img width="250" height="225" alt="P17010" src="https://github.com/user-attachments/assets/f2fa92ba-d93d-41ce-a8f5-aa972e810386" />

<img width="250" height="225" alt="P31553" src="https://github.com/user-attachments/assets/c9426653-6e56-47fd-b823-c91daa9ea6b5" />

<img width="250" height="225" alt="P44832" src="https://github.com/user-attachments/assets/f38ba7ed-771c-452d-b087-69a1d1185000" />


Reject 

<img width="250" height="225" alt="ILTJ180610 88+671547 2" src="https://github.com/user-attachments/assets/9963f86d-4fd9-42dc-8060-e43e2e215a75" />

<img width="250" height="225" alt="ILTJ175152 69+645433 8" src="https://github.com/user-attachments/assets/2d370b17-574c-455a-919b-e73bd306bc82" />

<img width="250" height="225" alt="P17340" src="https://github.com/user-attachments/assets/2defc2dd-9136-41b5-9d91-041a15bfd481" />

<img width="250" height="225" alt="P18923" src="https://github.com/user-attachments/assets/399295e6-01ee-4c8a-884e-2e8e9ce551c1" />

<img width="250" height="225" alt="P29623" src="https://github.com/user-attachments/assets/080dec48-04bd-4126-99cf-f80029661917" />

<img width="250" height="225" alt="P50892" src="https://github.com/user-attachments/assets/a200acd8-eb90-46e3-af42-c72992b36e91" />


## Next steps

1. Implementing calibration solution validation script in the delay-calibration workflow.
2. Further testing is recommended to ensure we check all edge cases.
3. The solution validation quality metrics may need to be refined for DD solutions.
4. A possible extension of this work could be to use the time-dependent quality metrics per station to automatically flag problematic data and improve the self-calibration.