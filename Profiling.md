We investigated PyProfQueue (https://github.com/uksrc-developers/PyProfQueue; written by Marcus Keil) in some detail - using the standard method described in the example.

This takes a standard run script and writes a profiling script that incorporates calls to the likwid v5.4 and Prometheus subpackages. This part of the package works; the profiling script is written OK and some preliminary system parameters are successfully dumped to a file. We tried it using a hello-world script and a python script which uses more CPU (by generating prime numbers).

There are two bugs which were found after some effort:

1) likwid-bench argument parsing does not work. The -w argument takes three quantities separated by colons, e.g. -W N:8GB:32 as in the example. The parsing does not interpret this properly: you need -W N:"8 GB":32 instead (i.e. manually intervene in the profiling script).

2) likwid-perfctr does not work as advertised. This is the routine which actually runs the script that does the work. The issue is that both the -t 300s (profile every 300s) and -o output.txt (dump the results to a file for later plotting) cannot be used together; the latter can be verified by examining the likwid-perfctr code. Using the two together causes likwid-perfctr to exit immediately and the script is not executed (including print statements on entry to the script).

### Future goals


It therefore seems that there are currently compatibility issues with the latest version of PyProfQueue and the external software packages it is dependent on, which we plan to look into further. We will try to discuss these things with Marcus Keil, who wrote the PyProfQueue code and used it successfully for profiling LOFAR-VLBI processing scripts in the past.


### Use of benchmon

benchmon has now been used to profile LINC-calibrator. It appears to work OK except that the batch job does not stop when LINC-cal stops (the job was still running 12 hours later and had to be stopped manually and benchmon-visu run manually thereafter).

The results are on dropbox as the plot file is rather large: https://www.dropbox.com/scl/fi/30wk6jtj1ve6joypblt1c/benchmon_fig.svg?rlkey=elcw2fvnqsd9v4ieuguk1vg6s&st=v38wtszc&dl=0

It seems to be OK - nb the job was run on just one node with EXCLUSIVE set to true, so should give a good idea of running on empty nodes. Comments welcome from those used to inspecting these things...
