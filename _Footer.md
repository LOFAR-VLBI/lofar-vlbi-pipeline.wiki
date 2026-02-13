
### Acknowledgements
The LOFAR VLBI pipeline and its scripts were developed by:I performed phase-only self-calibration on contaminated LOFAR sources using the facetselfcal.py pipeline within a Singularity container environment. I solved for scalar phase corrections with 2-minute solution intervals, which allowed me to track rapid ionospheric variations while maintaining sufficient signal-to-noise for stable calibration.

To mitigate contamination from extended diffuse emission, I used imaging settings with uniform-like weighting (robust = −1.5) and a uv-cut of 40 kλ, which effectively suppressed large-scale structure and focused on compact emission. I applied temporal smoothness constraints to the phase solutions (smoothness parameter = 40.0) to prevent spurious variations and overfitting, and I used single-channel (frequency-independent) solutions to improve the robustness of the calibration.

I carried out a single-phase-only self-calibration cycle. Most sources showed noticeable improvement in image quality, although one source was better before the calibration. 


<img width="1473" height="1452" alt="ILTJ125325 79+303635 5" src="https://github.com/user-attachments/assets/917dde4f-9898-4f38-b369-a42f59089a21" />

<img width="1473" height="1452" alt="ILTJ131028 61+322045 7" src="https://github.com/user-attachments/assets/a88b43d2-4f89-4a48-a0d3-dceec90d1ca7" />

<img width="1473" height="1452" alt="ILTJ134750 86+283624 3" src="https://github.com/user-attachments/assets/ab93a64f-43e3-42dc-91c0-372e3e573ce5" />

<img width="1473" height="1418" alt="ILTJ125325 79+303635 5_HR_LR_DESI" src="https://github.com/user-attachments/assets/89e451f5-1823-4cd1-af3c-c92cd5901966" />

<img width="1473" height="1418" alt="ILTJ131028 61+322045 7_HR_LR_DESI" src="https://github.com/user-attachments/assets/c2359e74-4485-4de4-a6bf-7baf2a3d25d7" />

<img width="1473" height="1418" alt="ILTJ134750 86+283624 3_HR_LR_DESI" src="https://github.com/user-attachments/assets/e425b1a2-73e6-4f04-a1be-055c17babaad" />

<img width="1473" height="1418" alt="ILTJ132626 48+314759 6_HR_LR_DESI" src="https://github.com/user-attachments/assets/be731d45-7e65-4f54-8b9f-ed121030ee28" />

<img width="1473" height="1452" alt="ILTJ132626 48+314759 6" src="https://github.com/user-attachments/assets/c4f1d289-1063-4d02-a779-8aca5f4c5159" />
