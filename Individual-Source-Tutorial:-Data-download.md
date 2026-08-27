## Staging

The data used for this tutorial are public, available to download via the [LOFAR Long Term Archive (LTA)](https://lta.lofar.eu/). In order to get these data, you will need to have accounts for both the LOFAR LTA and the linked StageIT service. Please follow the instructions on the LTA webpage to set up your accounts. Note that you made need to wait for a while for your accounts to be approved, so it is advised to carry this out as soon as possible.

The target data for the field have the obsid L767841, and the calibrator data (for 3C295) have obsid L767847. You can search for these data by clicking on the **"SEARCH DATA"** tab at the top of the LOFAR LTA webpage, then clicking on **"Advanced search"** > **"All Observations and Pipelines"** (as below). 


<p align="center">
<img width="550" height="400" alt="Screenshot 2026-08-25 at 16 03 32" src="https://github.com/user-attachments/assets/b6ccf273-e49c-4f0d-a0bd-402bb9e0fdb5">
</p>


After searching for the data, you will see the below. Click on the link below "Number Of Correlated DataProducts", then sort the data by "Central Frequency [MHz]" to order the subbands in order of decreasing frequency. Select only the subbands from 168.1641 MHz and below, as shown, and then click on "stage selected" above the table.

<p align="center">
<img width="700" height="250" alt="Screenshot 2026-08-25 at 16 14 47" src="https://github.com/user-attachments/assets/e93d932c-6a38-491b-a23b-924bf72c32a3" />
</p>
<p align="center">
<img width="700" height="350" alt="Screenshot 2026-08-25 at 16 19 58" src="https://github.com/user-attachments/assets/33579dbc-4b68-47dc-8334-e7ab2350471e" />
</p>

You should see the following page, with a Total filesize of 4.0 TB listed at the bottom. Once you click on "Confirm", you will be redirected to the StageIT service, where confirmation of your staging request should be displayed (second image). 

<p align="center">
<img width="600" height="450" alt="Screenshot 2026-08-25 at 16 41 14" src="https://github.com/user-attachments/assets/3e798c3a-1437-4e94-9d19-2b7970c03b9c" />
</p>

<!--<p align="center">
<img width="800" height="300" alt="image" src="https://github.com/user-attachments/assets/be51353f-aac2-4376-89a9-7b0cb19b480a" />
</p>--->

## Downloading

Once your data have been staged successfully, you will be able to download them -- a "Request status" of "success" indicates that your data has been staged and are available to be downloaded. Click on "With macaroons" to download a text file containing the list of URLs from which your data will be downloaded (make sure you see "success" next to "Request status" before you do this).

<p align="center">
<img width="850" height="400" alt="Screenshot 2026-08-25 at 17 09 34" src="https://github.com/user-attachments/assets/878a794c-5023-4140-ad95-d15bc1140836" />
</p>

Copy this text file to the directory on your cluster or personal computer in which you wish to download the data. You can download the data using a command like the following (note that the number preceding `_urllist_macaroons.txt` will differ here):

`wget -i 969459_urllist_macaroons.txt --no-check-certificate`

You will receive multiple .tar files for both the calibrator and target datasets. When in the directory with these .tar files in, these can be unpacked using the following bash script:

`for f in *.tar*; do tar -xf "$f"; done`

(Note that once unpacked successfully, you have the option of deleting these .tar files to clear up space, if required.)

Once the data are unpacked, you will be ready to move onto the next step: [LINC Calibrator](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/wiki/Individual-Source-Tutorial:-LINC-Calibrator). 

**Note**: make sure you have carried out all of the above steps for both the target field and calibrator before proceeding.


***

[Previous step](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/wiki/Individual-Source-Tutorial:-Software-and-setup) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Next step](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/wiki/Individual-Source-Tutorial:-LINC-Calibrator)

***

[Main tutorial menu](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/wiki/Individual-Source-Tutorial:-Complex-structure-in-an-FRII-source-revealed-by-LOFAR%E2%80%90VLBI)

<!--"For details on how to stage and download the relevant data, please refer to our page on [downloading data](https://github.com/LOFAR-VLBI/lofar-vlbi-pipeline/wiki/download)."--->