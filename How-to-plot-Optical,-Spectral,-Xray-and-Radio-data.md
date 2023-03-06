# Optical Data
This shows you how to generate a magnitude vs time plot.

```
import pandas as pd
import matplotlib.pyplot as plt

# Select the optical master file and import it
optical = pd.read_csv('SN2020bvc_Optical_Master.txt', sep='\t')

# Extract info about the filters in the data
bands = list(set(list(optical['band'])))

# Choose colours/fillstyles for the plots
colours = ["#D81B60","#1E88E5","#FFC107","#004D40", "#6661B9", "#9F48E1", "#444297"]
fills = ['none', 'full']

# Choose an offset for the data in the plot
offset = 1
for j, band in enumerate(bands):
    # Use pandas to select the points that correspond to the desired filter.
    
    # Use pandas to select the points that are upper limits.
    # Upper limits are represented by a 1 in the mag_limit column.
    upper_limits = optical.loc[(optical['band']==band) & (optical['mag_limit']==1)]['mag']
    limit_times = optical.loc[(optical['band']==band) & (optical['mag_limit']==1)]['time']
    
    # Use pandas to select the errors on the non-upper-limit points
    errors = optical.loc[(optical['band']==band) & (optical['mag_limit']!=1)]['dmag']
    
    # Use pandas to select the observation times and values.
    observations = optical.loc[(optical['band']==band) & (optical['mag_limit']!=1)]['mag']
    obs_times = optical.loc[(optical['band']==band) & (optical['mag_limit']!=1)]['time']
    
    # Plotting
    plt.plot(obs_times, observations+offset*j, label=str(band)+'+'+str(j*offset), marker='o', 
             linestyle='', color=colours[j%7], fillstyle=fills[j%2])
    plt.errorbar(obs_times, observations+offset*j, errors, 
                 linestyle='', color=colours[j%7], marker='')
    plt.plot(limit_times, upper_limits+offset*j, marker='v', linestyle='', 
             color=colours[j%7], fillstyle=fills[j%2])
    
# Make it look good
plt.xlabel('Time since GRB [days]')
plt.xscale('log')
plt.ylabel('Magnitude')
plt.legend()
plt.ylim([35, 16])
plt.xlim([0.06, 150])
plt.tick_params(which="minor", axis="x", direction="in")
plt.tick_params(which="major", axis="x", direction="in")
plt.tick_params(which="major", axis="y", direction="in")

plt.show()
```

You should see the following output:

![SN2020bvcOptical](https://user-images.githubusercontent.com/72733933/222423278-27fb8800-e8f3-4aa7-be6c-4606d23a1f47.png)

# Radio
This shows you how you can generate a flux density vs time plot.

```
import pandas as pd
import matplotlib.pyplot as plt

# Select the radio master file and import it.
radio = pd.read_csv('SN2020bvc_Radio_Master.txt', sep='\t')

# Select the frequency bands used
freqs = list(set(list(radio['freq'])))

# Choose colours for the plots
colours = ["#D81B60","#1E88E5","#FFC107","#004D40", "#6661B9", "#9F48E1", "#444297"]

for j, freq in enumerate(freqs):
    # Use pandas to select the points that correspond to the desired frequency range.
    
    # Use pandas to select the points that are upper limits.
    # Upper limits are represented by a 1 in the flux_density_limit column.
    upper_limits = radio.loc[(radio['freq']==freq) & (radio['flux_density_limit']==1)]['flux_density']
    limit_times = radio.loc[(radio['freq']==freq) & (radio['flux_density_limit']==1)]['time']
    
    # Use pandas to select the errors on the non-upper-limit points
    errors = radio.loc[(radio['freq']==freq) & (radio['flux_density_limit']!=1)]['dflux_density']
    
    # Use pandas to select the observation times and values.
    observations = radio.loc[(radio['freq']==freq) & (radio['flux_density_limit']!=1)]['flux_density']
    obs_times = radio.loc[(radio['freq']==freq) & (radio['flux_density_limit']!=1)]['time']
    
    # Plotting
    plt.plot(obs_times, observations, label=str(freq)+'GHz', marker='o', 
                                        linestyle='', color=colours[j%7])
    plt.errorbar(obs_times, observations, errors, linestyle='', color=colours[j%7], marker='')
    plt.plot(limit_times, upper_limits, marker='v', linestyle='', color=colours[j%7])

# Make it look good.
plt.xlabel('Time since GRB [days]')
plt.xscale('log')
plt.ylabel('Flux density [μJy]')
plt.yscale('log')
plt.legend()
plt.tick_params(which="minor", axis="x", direction="in")
plt.tick_params(which="major", axis="x", direction="in")
plt.tick_params(which="major", axis="y", direction="in")
plt.xticks([1e1, 1e2])

plt.show()
```

You should see the following output:

![SN2020bvcRadio](https://user-images.githubusercontent.com/72733933/222423955-0110bc8d-ea2e-4606-8c87-3adfa105119f.png)

# X-rays

```
import pandas as pd
import matplotlib.pyplot as plt

# Select the X-ray master file and load it.
xray = pd.read_csv('SN2020bvc_Xray_Master.txt', sep='\t')

# Select the energy ranges used
energies = list(set(list(xray['energy_range'])))

# Choose colours for the plots
colours = ["#D81B60","#1E88E5","#FFC107","#004D40", "#6661B9", "#9F48E1", "#444297"]

for j, energy in enumerate(energies):
    # Use pandas to select the points that correspond to the desired energy range.
    
    # Use pandas to select the points that are upper limits.
    # Upper limits are represented by a 1 in the flux_limit column.
    upper_limits = xray.loc[(xray['energy_range']==energy) & (xray['flux_limit']==1)]['flux']
    limit_times = xray.loc[(xray['energy_range']==energy) & (xray['flux_limit']==1)]['time']
    
    # Use pandas to select the errors on the non-upper-limit points
    errors = xray.loc[(xray['energy_range']==energy) & (xray['flux_limit']!=1)]['dflux']
    
    # Use pandas to select the observation times and values.
    observations = xray.loc[(xray['energy_range']==energy) & (xray['flux_limit']!=1)]['flux']
    obs_times = xray.loc[(xray['energy_range']==energy) & (xray['flux_limit']!=1)]['time']
    
    # Plotting
    plt.plot(obs_times, observations, label=str(energy), marker='o', 
                                               linestyle='', color=colours[j%7])
    plt.errorbar(obs_times, observations, errors, linestyle='', color=colours[j%7], marker='')
    plt.plot(limit_times, upper_limits, marker='v', linestyle='', color=colours[j%7])

# Make it look good.
plt.xlabel('Time since GRB [seconds]')
plt.xscale('log')
plt.ylabel('Flux [erg/cm^2/sec]')
plt.yscale('log')
plt.legend()
plt.tick_params(which="minor", axis="x", direction="in")
plt.tick_params(which="major", axis="x", direction="in")
plt.tick_params(which="major", axis="y", direction="in")

plt.show()
```

You should see the following output:

![SN2020bvcXray](https://user-images.githubusercontent.com/72733933/222424234-7860792d-0a38-4c29-8b35-87187c3d82a0.png)

# Spectra

```
from scipy.interpolate import interp1d
import numpy as np

# Select the Spectra master file and load it.
spectra = pd.read_csv('SN2020bvc_Spectra_Master.txt', sep='\t')
spectra.head()

# Select the epochs
epochs = list(set(list(spectra['time'])))

# Choose colours for the plots
colours = ["#D81B60","#1E88E5","#FFC107","#004D40", "#6661B9", "#9F48E1", "#444297"]

for j, epoch in enumerate(epochs):
    # Use pandas to select the points that correspond to the desired energy range.
    # Use pandas to select the observation times and values.
    flux = spectra.loc[(spectra['time']==epoch)]['flux']
    rest_wavelength = spectra.loc[(spectra['time']==epoch)]['rest_wavelength']
    
    # Scale the flux using the flux at 5000A.
    scaled_spectrum = spectra.loc[spectra['time'] == float(epoch)]
    flux = scaled_spectrum['flux']/(interp1d(scaled_spectrum['rest_wavelength'], scaled_spectrum['flux']))(np.array([5000]))
    
    
    # Plotting
    plt.plot(rest_wavelength, flux, label=str(np.round(float(epoch), 2))+' days', marker='', linestyle='-', color=colours[j%7])

# Make it look good.
plt.xlabel('Restframe Wavelength [Angstroms]')
plt.ylabel('Flux')
plt.legend()
plt.tick_params(which="minor", axis="x", direction="in")
plt.tick_params(which="major", axis="x", direction="in")
plt.tick_params(which="major", axis="y", direction="in")
plt.xlim([400, 10500])

plt.show()
```

You should see the following output:

![SN2020bvc_Spectra](https://user-images.githubusercontent.com/72733933/222801020-fa122404-7d12-404f-a299-646f22fab2e4.png)
