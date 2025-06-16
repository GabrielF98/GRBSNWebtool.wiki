The standardisation of multiple inhomogeneous data sources has been a major challenge in creating this webtool. Drawing data from multiple sources has resulted in the need to standardise varying units, normalisation criteria, reference frames and scaling for the data. 

The GRBSN webtool prefers the following units for standardisation purposes: 
* flux [erg cm−1 sec−1] for X-ray fluxes
* magnitudes [AB or Vega] for optical plots
* flux density [mJy] for radio plots

These units were chosen as they are the most commonly used units for these wavelength ranges and thus will be familiar to potential users of the tool. In some cases this required the conversion of units, which was normally handled during the creation of the master observational data files. The original units are retained in the tab-separated files containing the original data.

In some instances, units were omitted from tables presented in the literature. The most common example of this is the omission of units for optical magnitude. Where the unit information was unavailable, the units column will be populated with ‘‘unspecified’’.

Optical spectroscopy is another area with a lack of standardisation, as normalisation, units and scaling factors are often different between publications and online repositories. To deal with this issue, spectra plotted in the webtool are standardised so that their flux at rest-wavelength 5000 Å is equal to 1 (or the flux nearest to this wavelength if the spectrum does not include 5000 Å). The benefit of this method is that it does not rely on a complex transformation of the existing data
(e.g. by the removal of the continuum) and that it allows data from multiple sources to be plotted on the same axes with similar feature sizes. The data are saved in the tab-separated values format with the units that were supplied by the source.


Any remaining non-standard units are clearly identified for each datapoint presented in the tab-separated files or plotted on the webtool. A brief description of the units used for each point in these plots is provided if the user hovers over a plotted point. This is intended to inform users of the issues that still exist in regard to homogenising the unit space of such a large dataset.