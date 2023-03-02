# Imports needed
We use pandas to parse the webtool data:
```
import pandas as pd
import matplotlib.pyplot as plt
```

# Optical Data
```
# Select the optical master file and import it
optical = pd.read_csv('SN2020bvc_Optical_Master.txt', sep='\t')
optical.head()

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
