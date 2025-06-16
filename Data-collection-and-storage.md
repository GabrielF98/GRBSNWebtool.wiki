The majority of the GRB-SN associations in the tool have been confirmed in peer reviewed journals. We have downloaded and formatted the data presented in these publications, and presented it on the website of the GRBSN webtool.

# Identifying GRB-SNe


# Photometry / Spectroscopy 
This section includes observational data in Radio, Optical and X-rays. The sources of these data include:
* Peer reviewed articles found via an extensive NASA ADS search.
* Open Supernova Catalogue ([Guillochon et al., 2017](https://www.sciencedirect.com/science/article/pii/S2213133725000277?via%3Dihub#b37)) (OpenSN) - the public facing website no longer exists.
* Swift/XRT lightcurve [repository](https://www.swift.ac.uk/xrt_curves/) ([Evans et al., 2007](https://www.sciencedirect.com/science/article/pii/S2213133725000277?via%3Dihub#b26), [Evans et al., 2009](https://www.sciencedirect.com/science/article/pii/S2213133725000277?via%3Dihub#b25))
* The [Weizmann Interactive Supernova Data Repository](https://www.wiserep.org) (WISeREP)

The downloaded GRB-SN observations are organised into folders for each event (e.g. GRB980425-SN1998bw). These folders are contained in the "SourceData" folder of the GRBSN webtool. Each folder contain the observation data as text files. These files are formatted as described in https://github.com/GabrielF98/GRBSNWebtool/wiki/Data-format

Note that in the case of optical spectra and photometry obtained through the OpenSN API, the json format provided by this tool has been retained. Similarly, the X-ray data sourced from the Swift/XRT lightcurve repository retains its own custom file format.

A YAML file containing the citation information for these observation files is also stored in this folder. A example file can be found in [Appendix B of our paper](https://www.sciencedirect.com/science/article/pii/S2213133725000277?via%3Dihub#appB). This text file also lists the type of observation (Optical, NIR, UV, X-ray, Radio, Spectra etc.) and the time period covered by the observation (Early: prior to day 15 of the event, Late: Post day 15 of the event). Some of these categories were mainly used during data gathering but may be of interest to some users.

# Metadata
This type of data includes redshift, isotropic energy, duration of the events etc.

The metadata are stored in an SQL database, which is accessed by the webtool using the sqlite3 Python library. This database is split into three sub-tables. 

The main table contains data that was gathered from refereed papers using the NASA ADS for each association. This includes measurements such as the isotropic energy, redshift, T90, ejecta mass, nickel mass and more. 

The second table contains the peak magnitudes of the supernovae, both absolute and apparent, again gathered from the refereed papers found through the NASA ADS repository. 

The third table contains coordinate and trigger time/start time information. The data were taken from the Swift telescope website, GCNs, and from refereed papers. 

All tables list the uncertainties of the parameters where available. It should be noted that no alteration to the quantities gathered from the literature has been made, and it should not be assumed that all quantities of a particular type were computed based on similar assumptions. If required, detailed calculations of these parameters can often be found in the relevant publications, which are linked in the SQL database.

Within the database there are multiple entries for each GRB-SN association. This arose as a natural consequence of gathering the data, as multiple papers exist for each event, each with different methods resulting in slightly different values for the same quantity. All data gathered from these papers is displayed in the webtool, in order to present a full and nuanced overview of each association. Thus, some tables in the webtool show multiple values for a parameter. Once data is downloaded it is relatively simple for the user to deal with these multiple values.
