## Testing optimiser 

To check that the python optimiser is working as expected want to compare its optimisation results with those done by hand. This involves running g4beamline with a 10 keV beam that goes into helium gas at pressure 5 mbar and temperature 290 K, with a dc electric field that will be varied between 10 kV/m and 50 kV/m and a 5 T magnetic field. The aim is to see if the same optimum voltage is picked and that the same trends are seen using the optimiser. 

Trends seen when optimising by hand : 

* Between 15 kV/m and 20 kV/m efficiency is higher for lower voltages and maintained until ~ 700 mm where they all drop suddenly loss dropping more rapidly for lower voltages than higher
* Between 20 kV/m and 24 kV/m efficiency is maintained over a longer distance remaining constant after reaching equilibrium for 24 kV/m for the whole cell 
* 24 kV/m to 30 kV/m shows efficiency linearly decreases over the distance 
* The time spread for lower voltages was greater than that for higher voltages 

<img width="373" height="283" alt="number_of_muons_zntuples_one_plot_15_to_20" src="https://github.com/user-attachments/assets/7778bcaa-de0a-4b63-88c4-b51a7c526acb" />

<img width="373" height="283" alt="number_of_muons_zntuples_one_plot_20_to_24" src="https://github.com/user-attachments/assets/a45e5cca-9886-4bd7-82e0-73d4a7769e55" />

<img width="373" height="283" alt="number_of_muons_zntuples_one_plot_24_to_30" src="https://github.com/user-attachments/assets/a7255a37-987d-4625-9244-43458f29e5d9" />

<img width="373" height="283" alt="number_of_muons_zntuples_one_plot_15_20_26_30" src="https://github.com/user-attachments/assets/ee8f8030-3fb0-4df8-9d5b-1ba164474c8f" />

### What is a captured muon?

* For the optimiser attempted to minimise the muons greater than 5 keV because assuming that any muon less than 5 keV will have been captured 
* Below shows the initial optimiser results compared with the result obtained by optimising by hand 
* Chose to first do the muons at 500 mm and will then do the same optimisation for 300 mm
* From the results below the two optimisation look to be agreeing on the efficiency of captured muons and their corresponding E-field 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/a71bdcbc-eef2-4c5c-be5a-2c6dae341086" />

## Over a larger range of voltages 

* Can see that over a larger range of voltages the two methods still agree, and the optimiser was able to find a optimum that was missed by hand at ~ 11 kV/m 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/eed20ded-1b2c-42b0-aa46-33ae5943e71c" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/f04c7bbe-0940-4723-b00c-b5901413014e" />


<img width="440" height="350" alt="number_of_muons_zntuples_one_plot_15_20_26_30" src="https://github.com/user-attachments/assets/ee8f8030-3fb0-4df8-9d5b-1ba164474c8f" />

## Paschen factor 

* Wanted to see how the voltages related to the breakdown voltage for parameters 
* For 500 mm the breakdown voltage was approximately 0.0048 MV, and so 0.0096 MV/m
* For 300 mm the breakdown voltage was approximately 0.0033 MV, and so 0.01 MV/m 

<img width="377" height="275" alt="image" src="https://github.com/user-attachments/assets/1062e6fe-2327-4761-9dc3-299e7d83539d" />

<img width="377" height="275" alt="image" src="https://github.com/user-attachments/assets/a0ffd0ac-c63a-4260-a8a8-424cf9938e14" />



## Time and energy spread

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/ae07605f-be81-482b-863c-a0a62b58b6d8" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/544bf889-596f-461d-b18c-4fd03a94270e" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/20bed12a-2110-4ea0-bd90-d1544e4427d7" />


<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/bf91945e-e81c-40b3-a6a1-0667e1752657" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/e77aaa77-4524-426e-9787-75a860cb4f2b" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/6d89bb62-61e6-4df5-a670-eaa08bb509b9" />


## Time of arrival at 500 mm 

```python

import numpy as np 
import os

optimise_file = 'optimisation_trail.txt'

volt,N_great,N_less = np.loadtxt(optimise_file, unpack=True)

file_name = 'mean_std_spread_time.txt'

with open(file_name, 'a') as f:
		f.write('#'+ 'volt' + ' ' + 'mean' + ' ' + 'standard_deviation' +  ' ' + 'spread' + '\r\n')
f.close()

for i in volt :
	path = fr'/home/mh1163604/low_energy/making_stopping_curves/Sandwich_in_SRIM/trim/1/chris_cooling/moving_decelerating/tuning_time_1/10_ns_reacc/using_python/dc_cell/over_500mm/5_mbar/volt_{str(i)}'
	path_main = '/home/mh1163604/low_energy/making_stopping_curves/Sandwich_in_SRIM/trim/1/chris_cooling/moving_decelerating/tuning_time_1/10_ns_reacc/using_python/dc_cell/over_500mm/5_mbar/'

	os.chdir(path)

	file = 'Z500.txt'

	x,y,z,Px,Py,Pz,t,PDGid,EventID,TrackID,ParentID,Weight= np.loadtxt(file, unpack=True)
	t = t[~np.isnan(t)]

	os.chdir(path_main)

	mean = np.mean(t)
	standard_deviation = np.std(t)
	spread = standard_deviation/mean

	with open(file_name, 'a') as f:
		f.write(str(i) + ' ' + str(mean) + ' ' + str(standard_deviation) + ' ' +  str(spread) + '\r\n')
	f.close()



```

<details>

<summary>plotter.gpl</summary>

```
# Load styles
load "~/gpls/nature.journal"
load "~/gpls/bluegold-sl.colour"

set term pdfcairo

set mxtics 1

# Set axis labels
set xlabel "E-field (kV/m)"
set ylabel "Mean time (ns)"

set output 'mean_time_volts.pdf'

p[][] 'mean_std_spread_time.txt' u ($1*1e3):2  title "At 500 mm 5 mbar 290 K"

set output 'spread_volts_time.pdf'

set ylabel "Time spread (%)"

p[][] 'mean_std_spread_time.txt' u ($1*1e3):($4*1e2)  title "At 500 mm 5 mbar 290 K"

set output 'spread_volts_time_std.pdf'

set ylabel "Time spread (ns)"

p[][] 'mean_std_spread_time.txt' u ($1*1e3):($3*3)  title "At 500 mm 5 mbar 290 K"

```


</details>


## Average energy at 500 mm 

```python

import numpy as np 
import os

optimise_file = 'optimisation_trail.txt'

volt,N_great,N_less = np.loadtxt(optimise_file, unpack=True)

file_name = 'mean_std_spread.txt'

with open(file_name, 'a') as f:
		f.write('#'+ 'volt' + ' ' + 'mean' + ' ' + 'standard_deviation' +  ' ' + 'spread' + '\r\n')
f.close()

for i in volt :
	path = fr'/home/mh1163604/low_energy/making_stopping_curves/Sandwich_in_SRIM/trim/1/chris_cooling/moving_decelerating/tuning_time_1/10_ns_reacc/using_python/dc_cell/over_500mm/5_mbar/volt_{str(i)}'
	path_main = '/home/mh1163604/low_energy/making_stopping_curves/Sandwich_in_SRIM/trim/1/chris_cooling/moving_decelerating/tuning_time_1/10_ns_reacc/using_python/dc_cell/over_500mm/5_mbar/'

	os.chdir(path)

	file = 'Z500.txt'

	x,y,z,Px,Py,Pz,t,PDGid,EventID,TrackID,ParentID,Weight= np.loadtxt(file, unpack=True)
	E = (Px**2 + Py**2 + Pz**2)/(2*105.66)
	E = E[~np.isnan(E)]

	os.chdir(path_main)

	mean = np.mean(E)
	standard_deviation = np.std(E)
	spread = standard_deviation/mean

	with open(file_name, 'a') as f:
		f.write(str(i) + ' ' + str(mean) + ' ' + str(standard_deviation) + ' ' +  str(spread) + '\r\n')
	f.close()


```

<details>

<summary>plotter_energy.gpl</summary>


```
# Load styles
load "~/gpls/nature.journal"
load "~/gpls/bluegold-sl.colour"

set term pdfcairo

set mxtics 1

# Set axis labels
set xlabel "E-field (kV/m)"
set ylabel "Mean energy (eV)"

set output 'mean_energy_volts.pdf'

p[][300:825] 'mean_std_spread.txt' u ($1*1e3):($2*1e6)  title "At 500 mm 5 mbar 290 K"

set output 'spread_volts.pdf'

set ylabel "Energy spread (%)"

p[][] 'mean_std_spread.txt' u ($1*1e3):($4*1e2)  title "At 500 mm 5 mbar 290 K"

set output 'spread_volts_energy_std.pdf'

set ylabel "Energy spread (eV)"

p[][] 'mean_std_spread.txt' u ($1*1e3):($3*3*1e6)  title "At 500 mm 5 mbar 290 K"


set logscale y 
set format y "10^{%T}"
set mytics 10

set output 'mean_energy_volts_log.pdf'

p[][] 'mean_std_spread.txt' u ($1*1e3):($2*1e6)  title "At 500 mm 5 mbar 290 K"

```


</details>

