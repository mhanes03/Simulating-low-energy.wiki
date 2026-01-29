# Optimisation 

Using the same scipy function as Chris - differential evolution - will try to optimise parameters of the cooling cell. In Chris' optimisation he looked to minimise the number of muons with energy less than 10 keV at z = 1000 mm. This is because at 10 keV can assume it will be captured by the frictional cooling regime. In Chris' optimisation he looked at :  
* Helium Density
* Decelerating pulse z position
* Accelerating pulse velocity
* Accelerating pulse time delay
* Decelerating voltage
* Accelerating voltage

The first iteration of the python code to do this is shown in the snippet below : 

```python 
import subprocess 
from scipy.optimize import differential_evolution
import numpy as np

def func_g4(ez):
	g4_calc = subprocess.Popen(fr'apptainer run --app g4blmpi ~/g4blmpi_muoncooling_20250821.sif 16 cooling.g4bl ez2={ez[0]} > g4_out', shell=True)
	print ("g4 running simulation")
	
	# waits for the simulation to be finished 
	g4_calc.communicate()
	
	file = 'Z1000.txt'
	x,y,z,Px,Py,Pz,t,PDGid,EventID,TrackID,ParentID,Weight= np.loadtxt(file, unpack=True)
	E = (Px**2 + Py**2 + Pz**2)/(2*105.66)

	N = len(E>=0.01)
	return N

bounds = [(-2,-1)]
result = differential_evolution(func_g4, bounds)

print(result)

```

This was to test that could implement the function to run without error, it was able to optimise successfully. Need to decide how many parameters to optimise at the same time and which parameters to look at. From doing this can see that the bounds control the parameters you want to optimise for this iteration just had the decelerating voltage to be sampled between -1 and -2 to minimise the number of muons that have an energy greater than 10 keV at 1000 mm. 

Things needed to be added : 

* How to store each run of the g4 simulation so can plot how each set of parameters performs 
* How to add Paschen calculation so it will be added to the bounds 

Realised that N was not being found correctly and should found as shown in snippet below 

```python
N = (E > 0.01).sum()

```

To calculate the breakdown voltage will use the snippet below, adapted from https://commons.wikimedia.org/wiki/File:Paschen_curves.svg

```python 
def paschen(a, b, pd):
    # using gamma = 0.01
    V = b * pd / (np.log((a * pd) / np.log(1+1/.01)))
    return V

# for Helium 
a = 2.8 
b = 77 

# mbar to Torr 
p = 5*1.333

# cm
d = 100

V_breakdown = paschen(a, b, p*d)
print("Breakdown voltage for p =", p/1.333,"mbar", "and d =", d, "cm is",V_breakdown, "V")

```

To keep track of the optimisation values and the number of muons greater than 10 keV added writing to file at every iteration 

```python
	# to keep track of the parameter and number of muons
	with open(file_name, 'a') as f:
		f.write(str(ez[0]) + ' ' + str(N) + '\r\n')
	f.close()
```

<details>

<summary>optimise_time.py</summary>


```python
import subprocess 
from scipy.optimize import differential_evolution
import numpy as np

####################### calculating Paschen breakdown voltage ########################

def paschen(a, b, pd):
    # using gamma = 0.01
    V = b * pd / (np.log((a * pd) / np.log(1+1/.01)))
    return V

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
param_to_be_optimised = 'density'

with open(file_name, 'a') as f:
		f.write('#'+ param_to_be_optimised + ' ' + 'N_great' +  ' ' + 'N_less' + '\r\n')
f.close()

###################### running g4 and calculating number of muons E > 10 keV #############

def func_g4(bounds):
	# runs g4beamline from python
	g4_calc = subprocess.Popen(fr'apptainer run --app g4blmpi ~/g4blmpi_muoncooling_20250821.sif 16 cooling.g4bl 
        density_he={bounds[0]} > g4_out', shell=True)
	print ("g4 running simulation")
	
	# waits for the simulation to be finished 
	g4_calc.communicate()
	
	# to calculate the energy of all the muons from a chosen zntuple
	file = 'Z1000.txt'
	x,y,z,Px,Py,Pz,t,PDGid,EventID,TrackID,ParentID,Weight= np.loadtxt(file, unpack=True)
	E = (Px**2 + Py**2 + Pz**2)/(2*105.66)

	E_limit = 0.01
	N = (E > E_limit).sum()

	N_less = (E < E_limit).sum()

	with open(file_name, 'a') as f:
		f.write(str(bounds[0]) + ' ' + str(N) + ' ' +  str(N_less) + '\r\n')
	f.close()

	return N

##################### running optimisation ###############################################

# bounds controls what parameters are optimised 
bounds = [(8.4E-7,8.4E-6)]

# carries out the optimisation 
result = differential_evolution(func_g4, bounds)

print(result)

```


</details>

Able to save all the outputs from each of the simulation runs to a file so that can analyse each of the parameters 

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
param_to_be_optimised_3 = 'ez2'

with open(file_name, 'a') as f:
		f.write('#'+ param_to_be_optimised_1 + ' ' + param_to_be_optimised_2 + ' ' + 'Paschen volt' + ' ' + 'density' + ' ' + 'N_great' +  ' ' + 'N_less' + '\r\n')
f.close()

###################### running g4 and calculating number of muons E > 10 keV #############

def func_g4(bounds):
	# runs g4beamline from python
	density = bounds[1]*1.6E-4

	a = 2.8 
	b = 77 
	d = 100 

	R = 82
	T = 290
	M = 4 

	p = (density*R*T)/M
	p = p*760
	print(bounds[0],paschen(a, b, p*d))
	voltage = bounds[0]*paschen(a, b, p*d)

	path = fr'/home/mh1163604/low_energy/making_stopping_curves/Sandwich_in_SRIM/trim/1/chris_cooling/moving_decelerating/tuning_time_1/10_ns_reacc/using_python/test/volt_{str(voltage)}_density_{str(density)}'
	path_main = '/home/mh1163604/low_energy/making_stopping_curves/Sandwich_in_SRIM/trim/1/chris_cooling/moving_decelerating/tuning_time_1/10_ns_reacc/using_python/test/'

	os.mkdir(path)
	os.chdir(path)

	bash = subprocess.Popen('bash ~/bash/copy_files.sh', shell=True)

	bash.communicate()

	g4_calc = subprocess.Popen(fr'apptainer run --app g4blmpi ~/g4blmpi_muoncooling_20250821.sif 16 cooling.g4bl ez1={voltage} density_he={density} > g4_out', shell=True)
	print ("g4 running simulation")
	
	# waits for the simulation to be finished 
	g4_calc.communicate()
	
	# to calculate the energy of all the muons from a chosen zntuple
	file = 'Z1000.txt'
	x,y,z,Px,Py,Pz,t,PDGid,EventID,TrackID,ParentID,Weight= np.loadtxt(file, unpack=True)
	E = (Px**2 + Py**2 + Pz**2)/(2*105.66)
	
	os.chdir(path_main)

	E_limit = 0.01
	N = (E > E_limit).sum()

	N_less = (E < E_limit).sum()

	with open(file_name, 'a') as f:
		f.write(str(bounds[0]) + ' ' + str(bounds[1]) + ' ' + str(voltage) + ' ' + str(density) + ' ' + str(N) + ' ' +  str(N_less) + '\r\n')
	f.close()

	return N

##################### running optimisation ###############################################

# bound one be the paschen factor voltage/breakdown_voltage
# bound two to be the density factor density/1bardensity

# bounds controls what parameters are optimised 
bounds = [(0,1), (0, 1e-2)]

# carries out the optimisation 
result = differential_evolution(func_g4, bounds)


print(result)


```

When running the optimising sometimes the same variable is run again which means it will try to make the same directory again and then crash and so to avoid this included the snippet below to check if it already exists

``` python

	if os.path.exists(path) == True :
		os.chdir(path)
	else :
		os.mkdir(path)
		os.chdir(path)
```