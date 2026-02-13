### Rapthor vs. DDF subtraction

**Group members: David, Andre, Frits, Jurjen**

We currently subtract sources outside our 2.5 × 2.5 degree field of view using DDF solutions and models. However, this approach has led to cases of over- and under-subtraction, and the underlying cause has been difficult to identify. We therefore would like to investigate whether performing prediction and subtraction using Rapthor solutions yields more consistent and reliable results.

Andre ran Rapthor on a dataset from the Lockman Hole (processed by Frits). Rapthor needed about twice less CPU core hours. However, note that for a fair comparison we need to run both DDF and Rapthor on the same computing node with the same number of cores.

We compare Rapthor (left) and DDF (right) below:
<img width="2058" height="500" alt="image" src="https://github.com/user-attachments/assets/bb6bc873-fc61-4c2c-b103-e660ffc67f2d" />
<img width="2058" height="500" alt="image" src="https://github.com/user-attachments/assets/9acb40a5-c222-4eec-b9bf-edb7e23bad2c" />
<img width="2058" height="500" alt="image" src="https://github.com/user-attachments/assets/f66e9b14-9c81-4be0-af11-fb386f4f4022" />

Rapthor did worse for one of the brightest sources in the field, but at other less bright sources, Rapthor performs better.

David is currently working on the subtraction, using the model images and h5parm from Rapthor and using the subtraction method that we implemented last busy week: https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/wiki/1arcsec-upsample-subtract

**Next steps:**
- Comparing DDF vs. Rapthor subtraction.
- Deciding if DDF or Rapthor will be the default 6" pipeline for source subtraction and initial calibration solutions.