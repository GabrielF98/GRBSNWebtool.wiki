# Adding a new GRB-SN to the webtool
1. Create a new folder in SourceData/ - you should name this GRB<grb_id>_SN<sn_id>. You can omit the GRB or SN name if it is not needed.
2. Create a new folder in SourceData/GRB<grb_id>_SN<sn_id>/ called OriginalFormats/.
3. Create a readme.yml file. You can find a template [here](https://github.com/GabrielF98/GRBSNWebtool/blob/master/observation_info.yaml).


# Adding metadata to the webtool
1. Create an issue on GitHub using this [template](https://github.com/GabrielF98/GRBSNWebtool/issues/new?template=alert-us-about-missing-data.md).
2. Add the metadata parameters to a YAML file. You can find a template [here](https://github.com/GabrielF98/GRBSNWebtool/blob/master/database_entry.yaml). The keys in the file are explained in the template. If you don't see a parameter you want to add in the template, create an issue and the team will update the database accordingly.
3. Run the [yaml2db.py](https://github.com/GabrielF98/GRBSNWebtool/blob/master/Webtool/scripts/yaml2db.py) code with the relevant path.
4. If you have multiple sources of data, repeat steps 1 & 2. Once you are done with a file, you can remove these YAML files or place them in the OriginalFormats/ folder for this GRB-SN.
5. Run [adsapi.py](https://github.com/GabrielF98/GRBSNWebtool/blob/master/Webtool/scripts/adsapi.py) to get the source information from the ADS for the data you have just added.
6. Commit your changes and create a pull-request, in your pull-request you should reference your issue. The team will review this and be in touch with you if additional input is required.

# Adding observation data to the webtool
1. Create an issue on GitHub using this [template](https://github.com/GabrielF98/GRBSNWebtool/issues/new?template=alert-us-about-missing-data.md).
2. Add the unformatted data to the OriginalFormats/ folder for this GRB-SN. This should ideally be a text file.
3. Format your data and filename according to the rules in [Data-types, Storage and Formatting](https://github.com/GabrielF98/GRBSNWebtool/wiki/Data-types,-storage-and-formatting).
4. Run [tabletest.py](https://github.com/GabrielF98/GRBSNWebtool/blob/master/Webtool/scripts/tabletest.py). This will allow you to check that your data are correctly formatted.
5. Run [plotfuncs.py](https://github.com/GabrielF98/GRBSNWebtool/blob/master/Webtool/scripts/plotfuncs.py). This generates the master files for the relevant observing bands from any standardised data files.
6. Update readme.yml with any relevant data about your GRB-SN data. Make sure to include the filename and the reference. The reference should be in the form of an ADS URL.
7. Run [yamls2markdown.py](https://github.com/GabrielF98/GRBSNWebtool/blob/master/Webtool/scripts/tabletest.py) to generate a markdown file from the readme.yml. This file will appear as rendered markdown on the GitHub page for this GRB-SN.
8. Run [adsapi.py](https://github.com/GabrielF98/GRBSNWebtool/blob/master/Webtool/scripts/adsapi.py) to get the source information from the ADS for the data you have just added.
9. Commit your changes and create a pull-request, in your pull-request you should reference your issue. The team will review this and be in touch with you if additional input is required.


