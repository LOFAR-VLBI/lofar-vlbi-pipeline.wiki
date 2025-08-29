We investigated PyProfQueue (https://github.com/uksrc-developers/PyProfQueue; written by Marcus Keil) in some detail - using the standard method described in the example.

This takes a standard run script and writes a profiling script that incorporates calls to the likwid v5.4 and Prometheus subpackages. This part of the package works; the profiling script is written OK and some preliminary system parameters are successfully dumped to a file. We tried it using a hello-world script and a python script which uses more CPU (by generating prime numbers).

There are two bugs which were found after some effort:

1) likwid-bench argument parsing does not work. The -w argument takes three quantities separated by colons, e.g. -W N:8GB:32 as in the example. The parsing does not interpret this properly: you need -W N:"8 GB":32 instead (i.e. manually intervene in the profiling script).

2) likwid-perfctr does not work as advertised. This is the routine which actually runs the script that does the work. The issue is that both the -t 300s (profile every 300s) and -o output.txt (dump the results to a file for later plotting) cannot be used together; the latter can be verified by examining the likwid-perfctr code. Using the two together causes likwid-perfctr to exit immediately and the script is not executed (including print statements on entry to the script).

### Future goals

To talk to Marcus (likely a problem with different version of likwid which is easily changed) and re-run tests (first helloworld and then a cwl from the pipeline).
It therefore seems that there are currently compatibility issues with the latest version of PyProfQueue and the external software packages it is dependent on, which we plan to look into further. We will try to discuss these things with Marcus Keil, who wrote the PyProfQueue code and used it successfully for profiling LOFAR-VLBI processing scripts in the past.
