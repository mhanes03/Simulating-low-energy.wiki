## Varying pressure and voltage 

<details>

<summary>python_optimiser_old_5keV_criteria.py</summary>


```python

import subprocess 
from scipy.optimize import differential_evolution
import numpy as np
import os

####################### calculating Paschen breakdown voltage ########################

def paschen(a, b, pd):
    # using gamma = 0.01
    V = b * pd / (np.log((a * pd) / np.log(1+1/.01)))
    return V*1e-6

# for Helium 
a = 2.8 
b = 77 

# mbar to Torr 
p = 5*1.333

# cm
d = 100

V_breakdown = paschen(a, b, p*d)
print("Breakdown voltage for p =", p/1.333,"mbar", "and d =", d, "cm is",V_breakdown, "V")

######################## setting up file ################################################

file_name = 'optimisation_trail.txt'
param_to_be_optimised_1 = 'acc_paschen_factor'
param_to_be_optimised_2 = 'density_factor'
param_to_be_optimised_3 = 'volt'

with open(file_name, 'a') as f:
		f.write('#'+ param_to_be_optimised_1 + ' ' + param_to_be_optimised_2 + ' ' + 'volt' + ' ' + 'density' + ' ' + 'pressure' + ' ' + 'N_great' +  ' ' + 'N_less' + '\r\n')
f.close()

###################### running g4 and calculating number of muons E > 10 keV #############

def func_g4(bounds):
	# runs g4beamline from python
	density = bounds[1]*1.6E-4

	a = 2.8 
	b = 77 
	d = 30 

	R = 82.056
	T = 290
	M = 4.002602

	p = (density*R*T)/M
	p = p*760
	print(bounds[0],paschen(a, b, p*d))
	voltage = bounds[0]*paschen(a, b, p*d)

	# conver to MV/m
	voltage = voltage/(d*1e-2)

	path = fr'/home/mh1163604/low_energy/making_stopping_curves/Sandwich_in_SRIM/trim/1/chris_cooling/moving_decelerating/tuning_time_1/10_ns_reacc/using_python/dc_cell/vary_density_volt_2/volt_{str(voltage)}_density_{str(density)}'
	path_main = '/home/mh1163604/low_energy/making_stopping_curves/Sandwich_in_SRIM/trim/1/chris_cooling/moving_decelerating/tuning_time_1/10_ns_reacc/using_python/dc_cell/vary_density_volt_2/'

	if os.path.exists(path) == True :
		os.chdir(path)
	else :
		os.mkdir(path)
		os.chdir(path)

	bash = subprocess.Popen('bash ~/bash/copy_files.sh', shell=True)

	bash.communicate()

	g4_calc = subprocess.Popen(fr'apptainer run --app g4blmpi ~/g4blmpi_muoncooling_20250821.sif 16 input.g4bl E_field_magnitude={voltage} He_density={density} > g4_out', shell=True)
	print ("g4 running simulation")
	
	# waits for the simulation to be finished 
	g4_calc.communicate()
	
	# to calculate the energy of all the muons from a chosen zntuple
	file = 'Z300.txt'
	x,y,z,Px,Py,Pz,t,PDGid,EventID,TrackID,ParentID,Weight= np.loadtxt(file, unpack=True)
	E = (Px**2 + Py**2 + Pz**2)/(2*105.66)
	
	os.chdir(path_main)

	E_limit = 0.005
	N = (E > E_limit).sum()

	N_less = (E < E_limit).sum()

	with open(file_name, 'a') as f:
		f.write(str(bounds[0]) + ' ' + str(bounds[1]) + ' ' + str(voltage) + ' ' + str(density) + ' ' + str(p/760) + ' ' + str(N) + ' ' +  str(N_less) + '\r\n')
	f.close()

	return N

##################### running optimisation ###############################################

# bound one be the paschen factor voltage/breakdown_voltage
# bound two to be the density factor density/1bardensity

# bounds controls what parameters are optimised 
bounds = [(1,3), (0, 0.02)]

# carries out the optimisation 
result = differential_evolution(func_g4, bounds)


print(result)

```


</details>



<details>

<summary>optimiser_new_criteria.py</summary>



```python

import subprocess 
from scipy.optimize import differential_evolution
import numpy as np
import os

####################### calculating Paschen breakdown voltage ########################

def paschen(a, b, pd):
    # using gamma = 0.01
    V = b * pd / (np.log((a * pd) / np.log(1+1/.01)))
    return V*1e-6

# for Helium 
a = 2.8 
b = 77 

# mbar to Torr 
p = 5*1.333

# cm
d = 100

V_breakdown = paschen(a, b, p*d)
print("Breakdown voltage for p =", p/1.333,"mbar", "and d =", d, "cm is",V_breakdown, "V")

######################## setting up file ################################################

file_name = 'optimisation_trail.txt'
param_to_be_optimised_1 = 'acc_paschen_factor'
param_to_be_optimised_2 = 'density_factor'
param_to_be_optimised_3 = 'volt'

with open(file_name, 'a') as f:
		f.write('#'+ param_to_be_optimised_1 + ' ' + param_to_be_optimised_2 + ' ' + 'volt' + ' ' + 'density' + ' ' + 'pressure' + ' ' + 'N_not_eqm' +  ' ' + 'N_less_eqm' + ' ' + 'N_eqm' + '\r\n')
f.close()

###################### running g4 and calculating number of muons E > 10 keV #############

def func_g4(bounds):
	# runs g4beamline from python
	density = bounds[1]*1.6E-4

	a = 2.8 
	b = 77 
	d = 30 

	R = 82.056
	T = 290
	M = 4.002602

	p = (density*R*T)/M
	p = p*760

	print(bounds[0],paschen(a, b, p*d))
	voltage = bounds[0]*paschen(a, b, p*d)

	# conver to MV/m
	voltage = voltage/(d*1e-2)

	path = fr'/home/mh1163604/low_energy/making_stopping_curves/Sandwich_in_SRIM/trim/1/chris_cooling/moving_decelerating/tuning_time_1/10_ns_reacc/using_python/dc_cell/vary_density_volt_criteon_change/volt_{str(voltage)}_density_{str(density)}'
	path_main = '/home/mh1163604/low_energy/making_stopping_curves/Sandwich_in_SRIM/trim/1/chris_cooling/moving_decelerating/tuning_time_1/10_ns_reacc/using_python/dc_cell/vary_density_volt_criteon_change/'

	if os.path.exists(path) == True :
		os.chdir(path)
	else :
		os.mkdir(path)
		os.chdir(path)

	bash = subprocess.Popen('bash ~/bash/copy_files.sh', shell=True)

	bash.communicate()

	g4_calc = subprocess.Popen(fr'apptainer run --app g4blmpi ~/g4blmpi_muoncooling_20250821.sif 16 input.g4bl E_field_magnitude={voltage} He_density={density} > g4_out', shell=True)
	print ("g4 running simulation")
	
	# waits for the simulation to be finished 
	g4_calc.communicate()

	# to calculate the energy of all the muons from a chosen zntuple
	file = 'Z300.txt'
	x,y,z,Px,Py,Pz,t,PDGid,EventID,TrackID,ParentID,Weight= np.loadtxt(file, unpack=True)
	E = (Px**2 + Py**2 + Pz**2)/(2*105.66)

	plots = subprocess.Popen('bash ~/bash/plots.sh', shell=True)

	plots.communicate()
	
	os.chdir(path_main)

	E_mean = 0.0007
	spread = 0.14 
	std = E_mean*spread

	E_low = E_mean - 3*std
	E_high = E_mean + 3*std 

	N_less = (E < E_low).sum()
	N_high = (E > E_high).sum()

	N = N_less + N_high

	N_eqm = len(E) - N

	with open(file_name, 'a') as f:
		f.write(str(bounds[0]) + ' ' + str(bounds[1]) + ' ' + str(voltage) + ' ' + str(density) + ' ' + str(p/760) + ' ' + str(N) + ' ' + str(N_less) + ' ' + str(N_eqm) + '\r\n')
	f.close()

	return N

##################### running optimisation ###############################################

# bound one be the paschen factor voltage/breakdown_voltage
# bound two to be the density factor density/1bardensity

# bounds controls what parameters are optimised 
bounds = [(1,2), (0, 0.02)]

# carries out the optimisation 
result = differential_evolution(func_g4, bounds)


print(result)


```



</details>

* Simulated a 10 keV pencil beam going into different densities of helium and voltages applied across
* With a 5 T solenoidal magnetic field 
* This was varied between first 0 and 20 mbar for the pressure at a temperature 290 K 
* And for Paschen factor between 1 and 3 to control the voltages that are applied across the cell

## E < 5 keV criteria

<details>

<summary>plotter.gpl</summary>

```
# Load styles
load "~/gpls/nature.journal"
load "~/gpls/bluegold-sl.colour"

set term pdfcairo


# Set axis labels
set ylabel "Captured muons (%)"

set xlabel "Paschen factor"

set output 'captured.pdf'

p[][] 'optimisation_trail.txt' u 1:($7/1e2)  notitle, \
'1_and_2/optimisation_trail.txt' u 1:($7/1e2) w p pt 1 ps 1.0 lt 1 lc  rgb "#FF1694" lw 2 notitle


set output 'colour_coded.pdf'

set palette rgb 33,13,10
set colorbox
set cblabel 'Paschen factor'

set xlabel "Pressure (mbar)"

p 'optimisation_trail.txt' u ($5*1013):($7/1E2):1 w p palette notitle, \
'between_0.9/optimisation_trail.txt' u ($5*1013):($7/1E2):1 w p palette notitle, \
'1_and_2/optimisation_trail.txt' u ($5*1013):($7/1E2):1 w p palette notitle

set output 'colour_coded_without_0_to_1.pdf'

p[0:20][] 'optimisation_trail.txt' u ($5*1013):($7/1E2):1 w p palette notitle, \
'1_and_2/optimisation_trail.txt' u ($5*1013):($7/1E2):1 w p palette notitle

set output 'colour_coded_without_0_to_1_all.pdf'

p[][] 'optimisation_trail.txt' u ($5*1013):($7/1E2):1 w p palette notitle, \
'1_and_2/optimisation_trail.txt' u ($5*1013):($7/1E2):1 w p palette notitle


set output 'captured_density_more.pdf'

set xlabel "Density factor"
set xtics 0, 0.001, 0.05

p[][] 'optimisation_trail.txt' u 2:($7/1E2)  notitle, \
'1_and_2/optimisation_trail.txt' u 2:($7/1E2) w p pt 1 ps 1.0 lt 1 lc  rgb "#FF1694" lw 2 notitle

set output 'colour_coded_factor.pdf'


set xlabel "Density factor"
set xtics 0, 0.003, 0.022

p[0:0.022][] 'optimisation_trail.txt' u 2:($7/1E2):1 w p palette notitle, \
'between_0.9/optimisation_trail.txt' u 2:($7/1E2):1 w p palette notitle, \
'1_and_2/optimisation_trail.txt' u 2:($7/1E2):1 w p palette notitle

```


</details> 

* This was the results when optimising between a Paschen factor of one to three 
* And density factors between 0 and 0.02 (0 to 20 mbar)
* Extra optimising was done between one and two Paschen factors because it showed good efficiency values 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/278fbc50-8b14-4b0e-a56c-4f8c63cdf836" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/62a1ec43-4723-4b1c-af29-4717e5fe66bd" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/3f01ab43-692c-4582-8e8f-57e98482cd14" />

* From the results below think that the third graph shown above is showing how the efficiency changes for different equilibrium energies that are below 5 keV, can roughly see peaks at different pressures instead of one like shown below 
* Also the parameters with a Paschen factor of closer to one may be much higher because a captured muon is anything lower than 5 keV and so will be including both muons that haven't slowed enough and those who are very low energy 

## Changing the criterion for being a captured muon 

<details>

<summary>optimiser_plotter_paschen_and_pressure.gpl</summary>


```
# Load styles
load "~/gpls/nature.journal"
load "~/gpls/bluegold-sl.colour"

set term pdfcairo


# Set axis labels
set ylabel "Captured muons (%)"

set xlabel "Paschen factor"

set output 'captured.pdf'

p[][] 'optimisation_trail.txt' u 1:($8/1e2) notitle

set output 'colour_coded.pdf'

set palette rgb 33,13,10
set colorbox
set cblabel 'Paschen factor'

set xlabel "Pressure (mbar)"

p 'optimisation_trail.txt' u ($5*1013):($8/1E2):1 w p palette notitle

set output 'colour_coded_density.pdf'

set palette rgb 33,13,10
set colorbox
set cblabel 'Pressure (mbar)'

set xlabel "Paschen factor"

p 'optimisation_trail.txt' u 1:($8/1E2):($5*1013) w p palette notitle

set output 'captured_density.pdf'

set xlabel "Density factor"

p[][] 'optimisation_trail.txt' u 2:($8/1E2)  notitle


```


</details>

<details>

<summary>check_eqm.gpl</summary>


```
# Load styles
load "~/gpls/nature.journal"
load "~/gpls/bluegold-sl.colour"

set term pdfcairo

# Set axis labels
set ylabel "E/{/Symbol r} - S (MeV cm^{2}/g)"

set xlabel "Pressure (mbar)"

set output 'eqm.pdf'

set palette rgb 33,13,10
set colorbox
set cblabel 'Paschen factor'

set ytics mirror

p[][] 'optimisation_trail.txt' u ($5*1013):((($3*0.01)/$4) - 208.7):1 w p palette notitle

set output 'eqm_how_many.pdf'

set cblabel 'Captured muons (%)'

p[][] 'optimisation_trail.txt' u ($5*1013):((($3*0.01)/$4) - 208.7):($8/1e2) w p palette notitle

```


</details>


* These results are aiming for a mean equilibrium energy of 700 eV with a 14 % spread
* These parameters were chosen because this was the resulting beam from previous cooling cells and so could compare to the optimum found using bash scripts which was 24 kV/m for 5 mbar and 290 K helium gas 

* First graph looks to have curves for each Paschen factor over the pressures sampled, the peak amplitude increasing as the factor increases. The position of the peak also looks to be shifting to higher pressures as the Paschen factor increases.
* The height of the peaks show how many muons have reached the energy range for the 700 eV equilibrium, and so it could shifting to higher pressures as the Paschen factor increases to produce the same ratio so it balances with the stopping power at 700 eV 
* For the second graph it looks that the efficiency for best pressure at Paschen factor of two drops suddenly because it is above this voltage that the density and E-field no longer balance the stopping power at 700 eV as well and so for the efficiency to increase the pressure has to increase slightly
* The higher pressure values also begin to reach similar efficiencies as the low pressures (less than 8 mbar) as the Paschen factor gets closer to three

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/29d81918-bb85-4363-a5c9-0602db9ca941" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/148be503-aa6b-4637-84cc-2de298334e9c" />

* The plots below show on the y axis the difference between the effective electric field and the stopping power at 700 eV 
* A negative result suggests that the muons lost more energy and may have reached a lower equilibrium energy because the effective field is smaller than the stopping power at 700 eV 
* A positive result suggests that the muons may have reached a higher equilibrium energy as the effective field is larger than the stopping power at 700 eV 
* The stopping power used for the subtraction was taken from the SRIM data for muons in helium and for 700 eV the stopping power was estimated to be $208.7 \ MeV \ cm^{2}/g$

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/5fc5db56-e6eb-4049-8f5b-77f6f8a632c5" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/fb217796-1f36-431a-b69e-e2864491eb17" />

### Extra sampling between Paschen factors two and three

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/b145ed43-f1e4-4761-8f91-d6a5a709bcff" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/775118a9-4595-4ad1-bc38-30f41222e501" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/ce52f29c-7516-4f0b-b0d8-ccee4a1e127f" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/c5fb20a1-1f98-4042-946f-f53ab2229d62" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/0c5f1e0d-6978-4a37-a6dd-e987655d8c4d" />

## Changing the equilibrium energy 

To make the line plots of the captured muons versus the pressure the following bash, python and gpl script was used. The python script was used to round the Paschen factor to one decimal place and then the bash script used awk to separate the values into their own files. Then they were plotted using the gpl script in gnuplot.

<details>

<summary>sep_paschen.sh</summary>

```bash
python3 ~/python/round.py

for i in $(seq 1 0.1 3)
do 
	awk '$1 == '$i optimisation_trail_rounded.txt > P$i.txt
	sort -k 5n P$i.txt > Paschen$i.txt 

done 


```


</details>

<details>


<summary>round.py</summary>


```python

import numpy as np 


file_name = 'optimisation_trail.txt'

acc_paschen_factor,density_factor,volt,density,pressure,N_not_eqm,N_less_eqm,N_eqm= np.loadtxt(file_name, unpack=True)

acc_paschen_factor = np.round(acc_paschen_factor, 1)

with open(file_name, 'a') as f:
		f.write('#'+ 'acc_paschen_factor' + ' ' + 'density_factor' + ' ' + 'volt' + ' ' + 'density' + ' ' + 'pressure' + ' ' + 'N_not_eqm' +  ' ' + 'N_less_eqm' + ' ' + 'N_eqm' + '\r\n')
f.close()

file = 'optimisation_trail_rounded.txt'

for i in range (0, len(acc_paschen_factor)):
	with open(file, 'a') as f:
		f.write(str(acc_paschen_factor[i]) + ' ' + str(density_factor[i]) + ' ' + str(volt[i]) + ' ' + str(density[i]) + ' ' + str(pressure[i]) + ' ' + str(N_not_eqm[i]) +  ' ' + str(N_less_eqm[i]) + ' ' + str(N_eqm[i]) + '\r\n')


f.close()

```


</details>


<details>


<summary>connect_dots.gpl</summary>


```
# Load styles
load "~/gpls/nature.journal"
load "~/gpls/bluegold-sl.colour"

set term pdfcairo

# Set axis labels
set ylabel "Captured muons (%)"

set output 'colour_coded_connected.pdf'

set palette rgb 33,13,10
set colorbox
set cblabel 'Paschen factor'

set xlabel "Pressure (mbar)"

start = 1
step = 0.1 
end = 3

p 'Paschen1.0.txt' u ($5*1013):($8/1E2):1 w l palette notitle, \
'Paschen1.1.txt' u ($5*1013):($8/1E2):1 w l palette notitle, \
'Paschen1.2.txt' u ($5*1013):($8/1E2):1 w l palette notitle, \
'Paschen1.3.txt' u ($5*1013):($8/1E2):1 w l palette notitle, \
'Paschen1.4.txt' u ($5*1013):($8/1E2):1 w l palette notitle, \
'Paschen1.5.txt' u ($5*1013):($8/1E2):1 w l palette notitle, \
'Paschen1.6.txt' u ($5*1013):($8/1E2):1 w l palette notitle, \
'Paschen1.7.txt' u ($5*1013):($8/1E2):1 w l palette notitle, \
'Paschen1.8.txt' u ($5*1013):($8/1E2):1 w l palette notitle, \
'Paschen1.9.txt' u ($5*1013):($8/1E2):1 w l palette notitle, \
'Paschen2.0.txt' u ($5*1013):($8/1E2):1 w l palette notitle, \
'Paschen2.1.txt' u ($5*1013):($8/1E2):1 w l palette notitle, \
'Paschen2.2.txt' u ($5*1013):($8/1E2):1 w l palette notitle, \
'Paschen2.3.txt' u ($5*1013):($8/1E2):1 w l palette notitle, \
'Paschen2.4.txt' u ($5*1013):($8/1E2):1 w l palette notitle, \
'Paschen2.5.txt' u ($5*1013):($8/1E2):1 w l palette notitle, \
'Paschen2.6.txt' u ($5*1013):($8/1E2):1 w l palette notitle, \
'Paschen2.7.txt' u ($5*1013):($8/1E2):1 w l palette notitle, \
'Paschen2.8.txt' u ($5*1013):($8/1E2):1 w l palette notitle, \
'Paschen2.9.txt' u ($5*1013):($8/1E2):1 w l palette notitle, \
'Paschen3.0.txt' u ($5*1013):($8/1E2):1 w l palette notitle, \


```


</details>


### 500 eV 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/d9a8df06-0662-470a-8b73-2c147b731d51" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/99262cf1-34d5-4db0-81c9-a57e6c3026e4" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/0f9cc370-f08d-4169-9c2b-f1e22d2bf092" />

### 1 keV 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/9a2707b8-ff5c-444a-82fb-f3882ade5518" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/5fbe904f-7c0c-402d-a205-a78749688bee" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/ad67c3a1-26cf-4671-91bb-271643934e42" />

### 200 eV 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/689988a4-90a0-43a3-95bd-39e732f4e442" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/1981d250-a931-42f3-be74-a92e01fe4227" />


### 3 keV 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/985733d6-c76c-4539-b8f9-a96552dff5a0" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/89e41dc1-c996-4a87-b542-60b48125d1f9" />

