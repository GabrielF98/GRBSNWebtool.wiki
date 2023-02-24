# Types of plotted data
The plotted data comes in two forms: multiwavelength lightcurves and spectra. These are displayed on the relevant event page for the GRB-SN.

The plotted data come from the Master files for each wavelength range.

# Optical
We plot two kinds of data on the optical plots: data gathered from the Open Supernova Tool and data from refereed papers on NASA/ADS.

These plots show the apparent magnitude (in either AB or Vega) vs the observer time since the GRB trigger (in days). The plots are log scaled on the time axis.

The time axis is in observer time since the trigger time of the the GRB-SN.

# Radio
These plots show the flux density (in Janskys) vs the observer time since the GRB trigger (in days). The plots are log scaled on the time axis.

# X-ray
These plots show the flux (in erg/cm2/s) vs the observer time since the GRB trigger (in seconds). The plots are log scaled on both axes. The flux is plotted in the energy range of the instrument and is not scaled to a common energy range, this is indicated in the legend.

# Spectra
We plot two kinds of spectra on the spectrum plots: data gathered from the Open Supernova Tool and data from refereed papers on NASA/ADS.

These plots show flux (unitless) vs wavelength (in angstroms).

The data plotted in rest-wavelength wherever possible. In the case of the NASA/ADS papers a conversion is applied to the observed wavelength. This new rest-wavelength is then added to the spectrum file. In the case of the data from the OpenSN catalogue we assume that the data are provided in the observer frame unless specified otherwise. We then correct for this when plotting data.

The flux is scaled by dividing the spectrum by the flux at 5000 angstroms. If the spectrum does not cover the 5000A value then the nearest flux point is used for scaling.

