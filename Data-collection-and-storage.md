The majority of the GRB-SN associations in the tool have been confirmed in peer reviewed journals. We have downloaded and formatted the data presented in these publications, and presented it on the website of the GRBSN webtool.

# Identifying GRB-SNe
To identify historical GRB-SNe we started from published lists of these events, in particular [Cano et al. (2017)](https://www.sciencedirect.com/science/article/pii/S2213133725000277?via%3Dihub#b13). 

We also searched online repositories which list type Ic-BL SNe and GRB-SNe. These sources included:

*  The [Transient Name Server](https://www.wis-tns.org) (TNS)
*  The Swift XRT Catalogue ([Evans et al., 2009](https://www.sciencedirect.com/science/article/pii/S2213133725000277?via%3Dihub#b25), [Evans et al., 2007](https://www.sciencedirect.com/science/article/pii/S2213133725000277?via%3Dihub#b26))
* [General Coordinates Network Circulars](https://gcn.nasa.gov/circulars) (GCNs)
*  The [GRBSpec](http://grbspec.eu) webtool ([de Ugarte Postigo et al., 2014b](https://www.sciencedirect.com/science/article/pii/S2213133725000277?via%3Dihub#b20))

GRBs and SNe on these lists were cross-referenced by redshift and coordinates to identify associations. These associations were then confirmed by searching for peer-reviewed papers on NASA ADS. 

Now that a comprehensive list has been gathered for historical GRB-SNe, modern GRB-SNe will be added to the tool as they are confirmed. In some cases (particularly for new GRB-SNe), there may be no published papers available for a particular event. To keep the community informed in such cases, we cite the relevant General Coordinates Network (GCN) Circular for the given event.

Suspected GRB-SN associations may also appear in the tool, with their addition based on GCN Circulars where evidence for a supernova has been reported. To alert users to the unconfirmed nature of these events, the webtool presents a warning at the top of these pages. Additionally the database features a notes column which labels these as associations based solely on GCNs. This will allow users to exclude these unpublished associations from their research if they wish.

In the case of orphan GRBs, in which the Ic-BL is discovered prior to the GRB, it is possible that no GCN will be issued. In this case a new Ic-BL SN will likely be reported to TNS, which will motivate follow-up observations to search for signatures of a GRB in X-ray or Radio. Such associations may only be added to the webtool once a refereed paper appears on NASA ADS. In these instances the GRBSN webtool will be reliant on the community flagging missing events on the tool. For this reason it was important to make it easy to report issues via GitHub.

# Photometry / Spectroscopy 

# Metadata
This type of data includes redshift, isotropic energy, duration of the events etc.

The metadata are stored in an SQL database, which is accessed by the webtool using the sqlite3 Python library. This database is split into three sub-tables. 

The main table contains data that was gathered from refereed papers using the NASA ADS for each association. This includes measurements such as the isotropic energy, redshift, T90, ejecta mass, nickel mass and more. 

The second table contains the peak magnitudes of the supernovae, both absolute and apparent, again gathered from the refereed papers found through the NASA ADS repository. 

The third table contains coordinate and trigger time/start time information. The data were taken from the Swift telescope website, GCNs, and from refereed papers. 

All tables list the uncertainties of the parameters where available. It should be noted that no alteration to the quantities gathered from the literature has been made, and it should not be assumed that all quantities of a particular type were computed based on similar assumptions. If required, detailed calculations of these parameters can often be found in the relevant publications, which are linked in the SQL database.

Within the database there are multiple entries for each GRB-SN association. This arose as a natural consequence of gathering the data, as multiple papers exist for each event, each with different methods resulting in slightly different values for the same quantity. All data gathered from these papers is displayed in the webtool, in order to present a full and nuanced overview of each association. Thus, some tables in the webtool show multiple values for a parameter. Once data is downloaded it is relatively simple for the user to deal with these multiple values.
