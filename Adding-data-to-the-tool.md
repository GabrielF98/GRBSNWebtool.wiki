# Adding a new GRB-SN to the webtool
1. Create a new folder in SourceData/ - you should name this GRB<grb_id>_SN<sn_id>. You can omit the GRB or SN name if it is not needed.
2. Create a new folder in SourceData/GRB<grb_id>_SN<sn_id>/ called OriginalFormats/.
3. Create a readme.yml file. You can find a template [here](https://github.com/GabrielF98/GRBSNWebtool/blob/master/observation_info.yaml).


# Adding metadata to the webtool
1. Add the metadata parameters to a YAML file. You can find a template [here](https://github.com/GabrielF98/GRBSNWebtool/blob/master/database_entry.yaml). The keys in the file are explained in the template. If you don't see a parameter you want to add in the template, create an issue and the team will update the database accordingly.
2. Run the [yaml2db.py](https://github.com/GabrielF98/GRBSNWebtool/blob/master/Webtool/scripts/yaml2db.py) code with the relevant path.
3. If you have multiple sources of data, repeat steps 1 & 2. Once you are done with a file, you can remove these YAML files or place them in the OriginalFormats/ folder for this GRB-SN.
4. Run [adsapi.py](https://github.com/GabrielF98/GRBSNWebtool/blob/master/Webtool/scripts/adsapi.py) to get the source information from the ADS for the data you have just added.
5. Commit your changes and create a pull-request. The team will review this and be in touch with you if additional input is required.

# Adding observation data to the webtool
1. 


