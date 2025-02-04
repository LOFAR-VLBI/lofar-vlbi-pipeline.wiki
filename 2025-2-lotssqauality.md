Some notes (Tuesday)

Front end needs to

- Identify which type of file (npz, h5)
- Return list of antennas (in order of antenna columns)
- Type of delay solution: none, applied to phases, applied to phases and with TEC values
- Number of directions
- Then return
     * array of phases as function of (time,channel,antenna,direction)
     * whether solution is stokes I or (X,Y)

Back end needs to

- For each antenna/direction:
