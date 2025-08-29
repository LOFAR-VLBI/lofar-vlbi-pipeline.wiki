# Aims

We want to be able to apply the delay calibration solutions (created at the end of facetselfcal during delay calibration workflow) to the full input data (at the original phase center of the data). This provides better calibrated visibilities for wide-field imaging further DI and DD self-calibration. 

# Work

We added a step in the delay-calibration.cwl workflow that happens at the end, which applies the pre-generated final merged_addCS*.h5 file to the input MS files (usually 23 frequency-chunked MS files with LINC applied -- L*SB*_pre-cal.ms). See https://github.com/LOFAR-VLBI/VLBI-cwl/pull/25

The "apply_delay_allms" step now happens at the end of delay calibration 

```
    - id: apply_delay_allms
      in:
        - id: ms
          source:
            - select_concatenated_mss/output
            - msin
          pickValue: first_non_null
        - id: h5parm
          source: phaseup/solutions
        - id: apply_delay_solutions
          source: apply_delay_solutions
      out:
        - id: ms_out
      run: ../steps/applycal.cwl
      scatter: ms
      label: apply_delay_allms
      when: $(inputs.apply_delay_solutions)
```

We verified this works by comparing the outputs of the delay calibration with and without this step, to show that the outputted MS files have fast-varying phases taken out. This can then be used for robust wide-field imaging and further self-calibration.

# Future steps
None.