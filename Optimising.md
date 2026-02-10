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

## Differential evolution 

This is a stochastic population method and carries out : 
* Each pass of population the algorithm mutates each candidate by mixing with other candidate solutions to create a trial candidate 
* For the best1bin strategy that has been used it uses the equation below to create trial candidates : 
$b' = b_{0} + mutation*\left(pop[rand_{0}] - population[rand_{1}]\right)$
* In this method two members of the population are randomly chosen and their difference is used to mutate the best member given by $b_{0}$
* A trial vector is then created, a randomly chosen ith parameter and the trial is either taken from b' or the original candidate. The choice between b' and the original is decided by generating a random number between 0 and 1.
* If the random number is less than the recombination constant then parameters from b' are used 

To improve chance of finding a global minimum : 
* Larger population size
* Higher mutation
* Lower recombination 

These do slow convergence though because you are widening the search space

## Python optimisation code for energy range criteria 

<details>

<summary>optimise.py</summary>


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

	path = fr'/home/mh1163604/low_energy/making_stopping_curves/Sandwich_in_SRIM/trim/1/chris_cooling/moving_decelerating/tuning_time_1/10_ns_reacc/using_python/dc_cell/500_eqm/volt_{str(voltage)}_density_{str(density)}'
	path_main = '/home/mh1163604/low_energy/making_stopping_curves/Sandwich_in_SRIM/trim/1/chris_cooling/moving_decelerating/tuning_time_1/10_ns_reacc/using_python/dc_cell/500_eqm/'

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

	E_mean = 0.0005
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

This optimiser has criteria that the muon energy must lie within a range determined by the desired equilibrium energy, the optimiser will minimise the number of muons not in this range, therefore attempting to maximise those in the range. Initially a mean energy of 700 eV with a spread of 14 % was used because this was the resulting beam from one of previous cooling cells. The variables optimised here are the Paschen factor for the voltage and the density factor of a bar of helium at 290 K for the density of helium used. Varied the Paschen factor between one and three because from just optimising voltage value in a constant density this was the most efficient range. The density factor was varied between 0 and 0.02 (20 mbar) because this is the pressure range previous simulations laid within.

### How the script works : 

* First the range the optimiser optimises between for each variable is defined in the bounds 
* Then to run the optimisation the differential evolution function is called where the func_g4 is the function it uses to optimise 

```python
# bound one be the paschen factor voltage/breakdown_voltage
# bound two to be the density factor density/1bardensity

# bounds controls what parameters are optimised 
bounds = [(1,2), (0, 0.02)]

# carries out the optimisation 
result = differential_evolution(func_g4, bounds)

```

The snippet below is the function that calculates the breakdown voltage and is returned in MV

```python

def paschen(a, b, pd):
    # using gamma = 0.01
    V = b * pd / (np.log((a * pd) / np.log(1+1/.01)))
    return V*1e-6

```

* Then the first part of the function is shown below that is used in the optimisation 
* In this part the voltage and density values are calculated 

```python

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

	voltage = bounds[0]*paschen(a, b, p*d)

	# conver to MV/m
	voltage = voltage/(d*1e-2)
```

* This is done by taking the fraction for the density and multiplying it by the density of 1 bar of helium at 290 K 
* Then from this density the pressure can be calculated and will be converted to Torr as this is what the function requires
* Then the voltage can then be found by multiplying the result from the Paschen function and the fraction that has been selected by the optimiser 
* Before being put into the input file for g4 the voltage is converted to MV/m

```python

        path = fr'/home/mh1163604/low_energy/making_stopping_curves/Sandwich_in_SRIM/trim/1/chris_cooling/moving_decelerating/tuning_time_1/10_ns_reacc/using_python/dc_cell/1keV_eqm/volt_{str(voltage)}_density_{str(density)}'
	path_main = '/home/mh1163604/low_energy/making_stopping_curves/Sandwich_in_SRIM/trim/1/chris_cooling/moving_decelerating/tuning_time_1/10_ns_reacc/using_python/dc_cell/1keV_eqm/'

	if os.path.exists(path) == True :
		os.chdir(path)
	else :
		os.mkdir(path)
		os.chdir(path)

	bash = subprocess.Popen('bash ~/bash/copy_files.sh', shell=True)

	bash.communicate()
```

* The next part of the code above creates the directory for the variables currently being run so that the output is saved for each run. This was done using os 
* Then subprocess is used to run a bash script to copy over the input file into the new directory so that the simulation can be run from here 

```python 


	g4_calc = subprocess.Popen(fr'apptainer run --app g4blmpi ~/g4blmpi_muoncooling_20250821.sif 16 input.g4bl E_field_magnitude={voltage} He_density={density} > g4_out', shell=True)
	print ("g4 running simulation")
	
	# waits for the simulation to be finished 
	g4_calc.communicate()

```

* Above runs the input file and inputs the variables as these were set as unset in the input file and so can be edited when run 
* The .communicate() is so that the program waits for the simulation to be done before moving to the next line 

```python
    # to calculate the energy of all the muons from a chosen zntuple
	file = 'Z300.txt'
	x,y,z,Px,Py,Pz,t,PDGid,EventID,TrackID,ParentID,Weight= np.loadtxt(file, unpack=True)
	E = (Px**2 + Py**2 + Pz**2)/(2*105.66)

	plots = subprocess.Popen('bash ~/bash/plots.sh', shell=True)

	plots.communicate()
	
	os.chdir(path_main)

```

* The energy is calculated at the chosen distance along the cell, 300 mm
* Another bash script is run and this plots the energy distributions for each zntuple and the energy versus time plot, this so it is easy to check whether the simulation is converging on the correct parameters (reaching the right equilibrium)

```python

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
```

* The energy range is defined and the highest and lowest energy values allowed are determined 
* Then the number of muons outside of this range are found, and is stored by N 
* Then the number of muons in the equilibrium energy range is kept by N_eqm
* The values are written to file and the number outside of the range is returned to the differential evolution because this is the value it is trying to minimise
