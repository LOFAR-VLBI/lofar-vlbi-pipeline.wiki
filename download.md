# Download Data

To download your data, you must have an account in the LOFAR Long-Term Archive (LTA).

1. Visit the [LOFAR Long-Term Archive](https://lta.lofar.eu/).
2. Search for your data.
3. In "Data Product Types," select the "Observation Averaging Pipeline" options.

You will see all the “Observation” and “Averaging Pipeline” products. The “Averaging Pipeline” products are the ones you need. You will require both the calibrator datasets and the target datasets. Select both the calibrator datasets and the target datasets. Then, click on “Stage Selected” (the size will be several terabytes). This will display all the files, allowing you to submit the request.

   - You will receive an email titled "Staging request scheduled."
   - Once the data is ready for download, you will receive another email titled "Data ready for retrieval."
   - Be patient; the "Data ready for retrieval" notification may take some time.

4. The email will contain three `.txt` files. The file of interest is `html.txt`.
5. Download the data using the command:
   ```bash
   wget -i html.txt
   ```
6. You will receive multiple `.tar` files for both the calibrator and target datasets. These can be extracted using the following bash script:
   ```bash
   find /path/to/tar_file/directory/ -name "*.tar" -exec tar -xvf {} -C /path/to/untar_file/directory/ \;
   ```

Now you can proceed with the next steps.

For more detailed instructions on downloading data, refer to the [LOFAR LTA How-To Guide](https://www.astron.nl/lofarwiki/doku.php?id=public:lta_howto).