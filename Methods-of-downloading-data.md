# From the GRBSN webtool
You can download the photometry and spectroscopy data (observation data) from the dedicated event pages on the GRBSN webtool. 

For example, for SN2020bvc, you can go to https://grbsn.watchertelescope.ie/SN2020bvc, and click on "Download observations" (see image below). 

If you want to download the metadata (redshifts, T90 etc.) you can click on "Download tables" (see image below).

<img width="909" alt="Screenshot 2025-06-16 at 14 46 55" src="https://github.com/user-attachments/assets/80f0667a-00c2-48ff-9602-0d23fb2c7ddf" />


# Observation data API
The API is implemented using the flask-restx framework. Further methods may be added later, but currently the only supported method is the download of observational data. 

The [accessapi.py](https://github.com/GabrielF98/GRBSNWebtool/blob/master/Webtool/scripts/accessapi.py) script shows a basic example of how to get the data for a GRB-SN event using a Python script.

A simple extension of this script would allow the user to get any observational data from the GRBSN webtool.



