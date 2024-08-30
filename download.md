# Download data
To download your data, you must have an account in the LOFAR Longterm Archive.

- To download your data go to [LOFAR Longterm Archive](https://lta.lofar.eu/)
- Search your data.
- In Data product types, choose the 'Observation Averaging Pipeline' options.

You can see all the “Observation” and “Averaging pipeline” products. \
“Averaging pipeline” products which are the ones you want. You will need the calibrator datasets and also the target datasets. \
Now choose the calibrator datasets and also the target datasets. Click on the “stage selected” (size is few Tera Bytes). It will show all the files and then submit them.

- You will receive an email "Staging request scheduled".
- Once it is ready for download you will get another email "Data ready for retrieval".
- Keep patience: "Data ready for retrieval" will take some time.
- You will receive 3`.txt` files in the email, The file of your interest is `html.txt`
- Download the data using `wget -i html.txt`
- You will get a lot of `.tar` files of calibrator datasets and also the target datasets which can be extracted using the following bash script\
`find /path/to/tar_file/directory/ -name "*.tar" -exec tar -xvf {} -C /path/to/untar_file/directory/ \;`

- Now you can proceed further

[Instruction for downloading data](https://www.astron.nl/lofarwiki/doku.php?id=public:lta_howto)