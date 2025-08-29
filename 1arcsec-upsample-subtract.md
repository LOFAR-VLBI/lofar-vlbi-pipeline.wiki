Tammo-Jan implemented an option in the Transfer step that allows us to buffer upsampled data and combine it with a subtraction on the input data. This allows us to subtract directly after upsampling data from low to high data resolution during facet-subtraction, making our workflow faster/efficient.
<img width="1280" height="400" alt="image" src="https://github.com/user-attachments/assets/2525085c-36b2-4851-b1ef-5c209bafb402" />

### New workflow:
<img width="1124" height="400" alt="visualize_subtract drawio" src="https://github.com/user-attachments/assets/e493e7c8-277e-454e-b0e3-e21fa2069e2a" />

### Todo:
- Add step to: https://github.com/LOFAR-VLBI/lofar_vlbi_helpers/blob/main/elais_200h/advanced_facet_subtract/scripts/make_facet_ms.py
- Test on 1 subband (run workfow and check output after imaging)
- Move entire facet-subtraction workflow 
From: https://github.com/LOFAR-VLBI/lofar_vlbi_helpers/tree/main/elais_200h/advanced_facet_subtract
To: VLBI-cwl
