The API is implemented using the flask-restx framework. Further methods may be added later but currently the only supported method is the download of observational data. 

The [accessapi.py](https://github.com/GabrielF98/GRBSNWebtool/blob/master/accessapi.py) script which is located in the top directory of this repository shows a basic example of how to get the data for a GRB-SN event via a Python script.

A simple extension of this script using the async requests library functionality would allow the user to get any observational data from the webtool.

