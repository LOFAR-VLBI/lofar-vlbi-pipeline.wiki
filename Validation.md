# Aims

For a end-to-end non-interactive run of the VLBI pipeline, the calibration output needs to be automatically evaluated. This way, problematic results can be caught before they are provided to the user, and possible dealt with.

Validation needs to be performed on both the calibration solutions and the image, both for the in-field (delay) calibration and the direction-dependent calibration.

# Solution validation

The desired output of this step is a stop/continue.

## Metrics

### Phase solutions 

The ancient wisdom of assessing solutions is "if you can follow the trend by eye, it's probably okay". In the spirit of this, our initial idea was to quantify how well neighboring calibration solutions correlate. We took the difference between solutions along both the time and frequency axes and measured the standard deviation on these differences. Tests showed that this is very capable of detecting generally noisy solutions, but also that this strategy has a fundamental weakness. During the derivation of the calibration solutions, a smoothness constraint is applied along the frequency axis. This can improve the signal-to-noise ratio per solution, but it is also possible to over-smooth the solutions. If the smoothness constraint approaches the scale at which phase wraps occur, the solving breaks down and results in completely invalid solutions. Unfortunately, the same wide smoothness constraint forces the differences between channels to be minor, fooling the difference-based metric.

As an alternative metric, we investigated to what extent it is possible to separate the solutions into a real trend + variations on top of that trend. This is naturally immune to the resolution of the h5, and oversmoothing will also stand out as the solutions don't follow a smooth trend if this happens. This strategy proved much more effective at detecting problematic calibration solutions.

In detail, the strategy starts by taking the difference of the phase solutions along the frequency axis for every time slot and every station (from now on implicit, unless otherwise stated). The average of this gives an initial estimate for how fast the phases wrap along the frequency axis. After subtracting this from the phase solutions, all local variations remain in addition to a parabolic trend due to the fact that the ionosphere causes the phases to wrap faster towards lower frequencies. This parabolic term is then also subtracted from the phases through least-squares fitting. We attempted more direct methods like trying to estimate a second-derivative, but this is not robust enough. The least-squares fitting starts by obtaining initial guesses from the value of the phases in the center of the bandwidth and the curvature by brute-force attempting values within a wide-but-reasonable range. These initial guesses are then provided to the least-squares routine which find the best parabola through the solutions. Some special measures were taken to make sure that the fitting works well with phase-values, which wrap around from -pi to pi. With the parabola fit removed as well, the noise is estimated simply as the standard deviation on the remaing phase solutions.

By applying this method to around 10 different in-field calibrators, we mapped out what acceptable and unacceptable noise levels are. We find that the clearest separation can be obtained by applying a threshold of 45 degrees at the 90th percentile of noise as a function of time. 

Here, we show the breakdown for a particular station, starting with the original phase solutions:
<img width="1920" height="1440" alt="phases" src="https://github.com/user-attachments/assets/4dd29c3c-b90c-4e22-9b42-03a3038e352f" />

After subtracting the first-order phase-wrapping trend, the following remains:
<img width="1920" height="1440" alt="phases_desloped" src="https://github.com/user-attachments/assets/6225b933-88ba-4aa0-87ad-c6865519337b" />

Next, we subtract the parabolic shape and are left with only the noise on the solutions. In this case, this clearly reveals that the solutions are the start of the observation are of poor quality:
<img width="1920" height="1440" alt="phases_desloped2" src="https://github.com/user-attachments/assets/8697d34b-5565-4274-a276-16b4159ead7a" />

Finally, we can map these values to a quality metric between 0 and 1 and obtain:
<img width="2400" height="1500" alt="Q" src="https://github.com/user-attachments/assets/64ff7d48-89e8-4666-9a81-d567745c6217" />

# Image validation

[PLACEHOLDER]