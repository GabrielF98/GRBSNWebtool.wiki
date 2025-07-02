One of the major aims of the GRBSN webtool is to make all of the data for GRB-SNe available in one location. Key to this is the conversion of all of the data into a common format. This format is described here.

The downloaded GRB-SN observations and metadata are organised into folders for each event. These folders can be found at https://github.com/GabrielF98/GRBSNWebtool/tree/master/Webtool/static/SourceData.

# Observation data
This data-type includes observational data in Radio, Optical and X-rays. The sources of these data include:
* Peer reviewed articles found via an extensive NASA ADS search.
* Open Supernova Catalogue ([Guillochon et al., 2017](https://www.sciencedirect.com/science/article/pii/S2213133725000277?via%3Dihub#b37)) (OpenSN) - the public facing website no longer exists.
* Swift/XRT lightcurve [repository](https://www.swift.ac.uk/xrt_curves/) ([Evans et al., 2007](https://www.sciencedirect.com/science/article/pii/S2213133725000277?via%3Dihub#b26), [Evans et al., 2009](https://www.sciencedirect.com/science/article/pii/S2213133725000277?via%3Dihub#b25))
* The [Weizmann Interactive Supernova Data Repository](https://www.wiserep.org) (WISeREP)

## Tab-separated-values files
The original observation files sourced from the literature have been converted into the tab-separated values format described here. This step had to be carried out manually due to the diversity of file types and contents. **If you are uploading your own observations to the GRBSN webtool, they should be in this format**.

### Filenames
The filename should contain the name of the GRB, name of the SN and the type of data in the file. For example: GRB030329-SN2003dh_Radio.txt

All filenames should contain one of the following tags:

* `Xray` Any file containing observations from an X-ray telescope/satellite. 

* `Optical` Any file containing observations in the `NIR`, `IR`, Visible or `UV` ranges. 

* `Radio` Any file containing observations at Radio wavelengths. 

* `Spectra` Any file containing spectroscopic observations. 

If a file contains `NIR`, `IR` or `UV` data then it should also contain the relevant tag in it's filename. The filename should always contain the Optical tag even if there is no optical data in the file. 

In the case of a filename with multiple tags, each tag should be separated by an underscore. For example: GRB030329-SN2003dh_Optical_NIR.txt

If there are several files in the same wavelength, e.g. multiple optical files, an index should be added to each filename. For example: GRB030329-SN2003dh_Optical.txt, GRB030329-SN2003dh_Optical1.txt and GRB030329-SN2003dh_Optical2.txt.

### Data format
The data should be converted to the format shown below. Here is an example file:

```
date	time	freq	flux_density	dflux_density	VLA_Project_Code	date_unit	time_unit	freq_unit	flux_density_unit
2004-Dec-09	621.2	1.4	650	70	AF414	yyyy-month-deciday	days	GHz	microJy
2004-Dec-09	621.2	8.5	250	30	AF414	yyyy-month-deciday	days	GHz	microJy
2004-Dec-23	635.1	1.4	590	70	AF414	yyyy-month-deciday	days	GHz	microJy
```

There are two main types of column: one type contains data, and the other type of column describes the units for the data column. The columns and the data therin are separated by tabs. The categories available for the data are listed below. 

If a 'd' precedes a column name, e.g. `dmag`, this is an error column for the relevant datatype, the units are the same as for the datatype.

If '_limit' comes after a column name, e.g. `mag_limit`, this is a limit column for the relevant datatype. Is the data an upper limit (1), not a limit (0) or a lower limit (-1). Added by the plotfuncs.py code. 

### Column names
The following keywords appear as column names in the tab-separated values files. Not all keywords appear in all files, a keyword only appears if the original data required this keyword.

There are five major column types: data columns, e.g. `mag` for magnitude; type columns, e.g. `mag_type` - apparent/absolute; unit columns, e.g. `mag_unit`; error columns, e.g. `dmag`; and boolean flag columns, e.g. `extinction_corrected`. 

**All files must contain the `time` column, along with at least one data column and any associated columns.**

While column names may differ between files with different data types (Radio, Optical, X-ray, Spectra), all observational data within these types has been cast into the same format, with conversions performed where necessary.

#### Common keywords
These keywords might appear in any file. 

##### Dates and Times
`time` should always appear in all files. The time column holds the elapsed observer time since the explosion. 

Where data have been published with reference to the date of observation, the `time` column has been computed from the explosion epoch and the observation date, without accounting for redshift. For GRB-SNe the explosion epoch is the trigger time of the GRB, whereas for an orphan-GRB, the explosion time of the SN is used. 

In a future update to the tool, it will be possible to toggle rest-frame times for all events, however currently no such changes have been made to the times as provided in the source material. This is in part due to issues in confirming which times are already quoted in the rest frame.

  * `date` The date of observation. 
  
  * `date_unit` The unit of the date of observation. The options are:
  
    * `yyyy-month-deciday` The year, month and decimal day.
    
    * `yyyy-mm-deciday` The year, numerical month and  decimal day.
    
    * `utc` = `yyyy-mm-ddThh:mm:ss` UTC time format. The year, numerical month, then a T, then day and hours, min, sec.
    
    * `yyyy-month-dd-hh:mm:ss` The year, month, day and hours, min, sec.
    
    * `yyyy-mm-deciday-deciday` The year, numerical month and  decimal day - range.
    
    * `yyyy-month-deciday-month-deciday` The year, month and deciday, both are ranges.
    
    * `yyyy-month-deciday-deciday` The year, month and decimal day - range.
    
    * `yyyy-month-dd-hh:mm` The year, month, day and hours and minutes.
    * `yyyy-month-dd-hh:mm-hh:mm` Epoch range with the month as a three letter code. 
    
    * `yyyy-mm-dd-hh:mm-hh:mm` Epoch range in standard time format
    * `yyyy-month-dd-hh.h-hh.h` Year, month, day and decimal hour range.
    
    * `MJD` Modified Julian Day.
    * `MJD-MJD` Modified Julian Day - range. 
  
  * `time` The elapsed time since the reference point of the data. If known, the GRB trigger time is used, otherwise the explosion time of the SN is used.
  
  * `time_unit` Unit for the elapsed time. The options are:
  
    * `seconds`
    
    * `kiloseconds`
    
    * `hours`
    
    * `days`
    
 * `dtime` Error on the time. 
 
 * `time_frame` Are the times in the rest frame of the observer or of the event. This was a late addition to the webtool files so it is not included for GRBs between 2000-2005. We will work to updated this in future. Options are:
    * `event` For times given in the rest frame of the event.
    * `observer` For times given in the rest frame of the observer. 

##### Miscellaneous
* `integration` The duration of the observation. The default unit is seconds. This may have been converted from an exposure column in the original file. 

* `integration_unit` The units for the integration time. Standard time units will be used. 

* `reference` Usually added by the plotfuncs.py code, this is taken from the `filesources.csv` file and provides a direct url to the paper or resource from which the file came.

* `instrument` The names of the instrument used to take data. The options are:
 
   * `HST` The Hubble Space Telescope
   * `OGLE 1.3 m`
   * `Baade 6.5 m`
   * `Baade`
   * `CTIO 4 m`
   * `dP` The duPont 2.5m telescope
   * `AAT` 
    
#### Spectra keywords
* `obs_wavelength` The observed wavelength of the observation. 

* `rest_wavelength` The rest frame wavelength of the observation. Calculated by dividing the observed wavelength by 1+z, where z is the redshift. 

* `wavelength_unit` Unit for wavelength. The options are: 
   * `angstroms`for angstroms.
   * `nm` for nanometers.

* `flux` The observed flux.

* `flux_unit` Unit for the flux. The options are: 
   *  `uncalibrated` used when we don't know the unit or when the flux is uncalibrated; 
   *  `calibrated` is used when some calibration has been done but the units were not provided; 
   *  `erg/s/cm2/A` erg per second per square cm per angstrom.

* `dflux` The error on the source flux. 

* `redshift` If not already in the file this will be obtained from one of the references in the table at the top of the event webpage. 

* `sky_flux` Sometimes measured when spectra are taken. It is in the same units as the flux of the source. 

#### X-ray keywords
* `flux` The received flux of the source.
 
* `flux unit`  The units used for the flux of the source. The options are:
   * `erg/cm^2/sec`

* `dflux` The error on the source flux. 

* `flux_limit` Is the source flux an upper limit (1), not a limit (0) or a lower limit (-1). Added by the plotfuncs.py code.

* `unabsorbed flux` The unabsorbed flux of the source.

* `unabsorbed flux unit`  The units used for the flux of the source. The options are:
   * `erg/cm^2/sec`

* `energy_range` The energy range of the xray data.

* `HR` The harndess ratio.

* `dHR` The error on the harness ratio.
 
* `N_H` The excess Galactic absorption. Default unit is `cm^-2`

#### Radio keywords
* `freq` The frequency of the radio band. 

* `freq_unit` The unit for the frequency of the radio band. The options are:
   * `GHz`
   * `MHz`

* `flux_density` The flux density of the source. 

* `dflux_density` Error on the flux density. 

* `flux_density_unit` The unit for the flux density of the source. The options are:
   * `Jy` Jansky.
   * `milliJy` milli Jansky. 
   * `microJy` micro Jansky. 
   * `Jy beam^-1` Jansky per beam.
   * `milliJy beam^-1` milli Jansky per beam.
   * `microJy beam^-1` micro Jansky per beam.

* `flux_density_limit` Is the flux density an upper limit (1), not a limit (0) or a lower limit (-1). Added by the plotfuncs.py code.  

* `seeing` The seeing. Default unit is `arcseconds`.

* `beam` The size of the telescope beam, default unit is `arcseconds`.

* `beam_unit` The unit associated with the beam. The options are: 
   * `arcseconds^2`

* `bandwidth` The bandwidth of the observation.

* `bandwidth_unit` Unit of the bandwidth. The options are:
   * `GHz`
   * `MHz`

* `optical_depth` Optical depth along the line of sight to the source. 

* `polarisation` Degree of polarisation of the source.

* `system_noise_temp` The radio system noise temperature in Kelvin. 

* `VLA_Project_Code` Used in VLA data. 

* `position_angle`  

#### Optical keywords 
* `mag` Magnitude of the source.

* `dmag`/`dmag2` Error on the magnitude. `dmag2` represents a second error column used when there are assymmetric errors, in this case the first column is th e + error and the second is the - error.

* `mag_unit` The units used for the magnitude of the source. The options are:

  * `Vega` 

  * `AB`

  * `unspecified` Used when neither AB nor Vega are clearly specified.

* `mag_type` Supplied only when data are in absolute magnitudes. Not included for GRBs from 2000-2005. Options are:
   * `apparent`
   * `absolute`.

* `mag_limit` Is the magnitude an upper limit (1), not a limit (0) or a lower limit (-1). Added by the plotfuncs.py code.

* `seeing` The seeing. Default unit is `arcseconds`.

* `counts` The total counts received by a CCD or other instrument.

* `dcounts` The error on the counts.

* `flux_density` The flux density of the source. 

* `dflux_density` Error on the flux density. 

* `flux_density_unit` The unit for the flux density of the source. The options are:
   * `milliJy` milli Jansky. 
   * `microJy` micro Jansky. 

* `flux_density_limit` Is the flux density an upper limit (1), not a limit (0) or a lower limit (-1). Added by the plotfuncs.py code.

* `aperture` The size of the aperture used in the observation. Default unit is `arcseconds`.

* `extinction` The correction to the magnitude due to extinction, measured in the associated band and with the associated units.

* `extinction_corrected` Have the data been extinction-corrected. Not included for GRBs from 2000-2005. Options are:
   * `true`
   * `false`

* `kcorr` The k correction. Used in optical/NIR/UV This will be followed by the relevant bands being corrected between e.g. `kcorr_vs` for correction from V to STIS.
  * `kcorr_bs`

* `wavelength` The wavelength of the observtion. 

* `wavelength_unit` Unit for wavelength. The options are: 
   * `angstroms`for angstroms.
   * `nm` for nanometers.

* `airmass` Airmass.

* `band` The filter used for the observation. A list of the bands is given here for reference purposes:
   
    **Johnson-Cousins Filters**
    * `U`
    * `B`
    * `V`
    * `R`
    * `H`
    * `I`
    * `J`
    * `K_{s}`
    * `R_{c}`
    * `J_{s}`
    * `R_{s}`
    * `I_{c}`

   **SDSS Filters**
    * `g'`
    * `r'`
    * `i'`
    * `z'`
    * `u'`

   **Strömgren-Crawford Filters**
    * `u`
    * `v`
    * `b`
    * `y`
    * `N`
    * `W`

   **GROND Filters**
    * `g`
    * `r`
    * `i`
    * `z`
    * `u`
   
   **UVOT Swift Filters**
    * `UVU`
    * `UVV`
    * `UVB`
    * `UVW1`
    * `UVW2`
    * `UVM2`
    * `UVWh`

    **Hubble Space Telescope Filters**
    * `F125W`
    * `F336W`
    * `F450W`
    * `F435W`
    * `F555W`
    * `F606W`
    * `F702W`
    * `F814W`
    * `F850LP`
    * `G102`

* Please note that the central wavelength for each filter differs between instruments; e.g. the central wavelength for GROND g filter is 452.7 nm while for the SWOPE2 g filter it's 477.4 nm


## Master observation files
The final step in file standardisation is to create a master file for each data type (Optical, Spectra, Radio & X-ray). The master files are used as the source of the plotted data for each event.

This master file is generated by merging all of the standardised tab-separated values files for the relevant wavelength range. This master file contains the reference information for each piece of data, allowing the user to follow the whole chain of data processing back to the source. This is usually accomplished by running the [plotfuncs.py](https://github.com/GabrielF98/GRBSNWebtool/blob/master/Webtool/scripts/plotfuncs.py) code on the SourceData folder for a GRB-SN. 

## readme.yml
A README YAML file was created for each GRB-SN during the standardisation process to provide a link between the tab-separated values files and any metadata or notes that were associated with the downloaded data or its processing. This may include notes about observing conditions and instruments used, a link to the source publication and information about the type of data contained in each observation file for the GRB-SN. This text file also lists the type of observation (Optical, NIR, UV, X-ray, Radio, Spectra etc.) and the time period covered by the observation (Early: prior to day 15 of the event, Late: Post day 15 of the event).

A template readme.yml can be found at https://github.com/GabrielF98/GRBSNWebtool/blob/master/observation_info.yaml.

This file is also viewable as a procedurally generated markdown document on GitHub (README.md). The md file is generated by running [yamls2markdown.py](https://github.com/GabrielF98/GRBSNWebtool/blob/master/Webtool/scripts/yamls2markdown.py).

## Open SN JSON files
Note that in the case of optical spectra and photometry obtained through the OpenSN API, the json format provided by this tool has been retained. We will convert these filetypes in time.

## Swift XRT lightcurve files
X-ray data sourced from the Swift/XRT lightcurve repository retains its own custom file format.

# Metadata
This type of data includes redshift, isotropic energy, duration of the events etc.

The metadata are stored in an SQL database, which is accessed by the webtool using the sqlite3 Python library. This database is split into three sub-tables. 

The main table contains data that was gathered from refereed papers using the NASA ADS for each association. This includes measurements such as the isotropic energy, redshift, T90, ejecta mass, nickel mass and more. 

The second table contains the peak magnitudes of the supernovae, both absolute and apparent, again gathered from the refereed papers found through the NASA ADS repository. 

The third table contains coordinate and trigger time/start time information. The data were taken from the Swift telescope website, GCNs, and from refereed papers. 

All tables list the uncertainties of the parameters where available. It should be noted that no alteration to the quantities gathered from the literature has been made, and it should not be assumed that all quantities of a particular type were computed based on similar assumptions. If required, detailed calculations of these parameters can often be found in the relevant publications, which are linked in the SQL database.

Within the database there are multiple entries for each GRB-SN association. This arose as a natural consequence of gathering the data, as multiple papers exist for each event, each with different methods resulting in slightly different values for the same quantity. All data gathered from these papers is displayed in the webtool, in order to present a full and nuanced overview of each association. Thus, some tables in the webtool show multiple values for a parameter. Once data is downloaded it is relatively simple for the user to deal with these multiple values.

