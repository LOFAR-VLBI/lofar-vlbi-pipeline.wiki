# Download your data

The description below may be outdated due to recent changes to the LTA. 
We advice using [FLoCS LTA](github.com/FLOCSoft/flocs-lta) for a more up to date and automated way to download LTA data more easily.

---

To download your data, you must have an account in the LOFAR Long-Term Archive (LTA).

1. Visit the [LOFAR Long-Term Archive](https://lta.lofar.eu/).

2. Go to "SEARCH DATA".

    * Use the "Basic Search" option to download the data using RA, DEC.
    * Use the "Advanced Search" option to download the data if you know the SAS ID of the observation.

3. In "Data Product Types," select the "Observation Averaging Pipeline" option.

You will see all the “Observation” and “Averaging Pipeline” products. The “Averaging Pipeline” products are the ones you need. You will require both the calibrator and the target datasets.

4. Select both the calibrator datasets and the target datasets. Then, click on “Stage Selected” (the size will be several TBs). This will display all the files and allow you to submit the request.

    * You will receive an email titled "Staging request scheduled."
    * Once the data is ready for download, you will receive another email titled "Data ready for retrieval."
    * Be patient; the "Data ready for retrieval" notification may take some time.

5. The email will contain three `.txt` files. The file of interest is `html.txt`.
6. Download the data using the command:
   ```bash
   wget -i html.txt
   ```
7. You will receive multiple `.tar` files for both the calibrator and target datasets. These can be extracted using the following bash script:
   ```bash
   find /path/to/tar_file/directory/ -name "*.tar" -exec tar -xvf {} -C /path/to/untar_file/directory/ \;
   ```

Now you can proceed with the next steps.

For more detailed instructions on downloading data, refer to the [LOFAR LTA How-To Guide](https://www.astron.nl/lofarwiki/doku.php?id=public:lta_howto).