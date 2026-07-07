## Optimising only voltage 

This optimising on voltage through the Paschen factor, which is the fraction of the voltage breakdown the voltage is. This is for a constant pressure value which can be changed in the function. Link to the script is [here](https://github.com/mhanes03/Simulating-low-energy/blob/main/python/optimiser_125mbar.py)

### Things to check if you run it : 

1. The paths are correct to your directory (snippet below shows the occurrences of the path you need to check is right for your directory)

```python 
path = fr'/mnt/ceph/home/mh1163604/experiment/optimise_4cm_200/different_pressures_optimisations/125mbar/volt_{str(volt)}'
path_main = '/mnt/ceph/home/mh1163604/experiment/optimise_4cm_200/different_pressures_optimisations/125mbar/'

if os.path.getsize(fr'/mnt/ceph/home/mh1163604/experiment/optimise_4cm_200/different_pressures_optimisations/125mbar/volt_{str(volt)}/{file}') == 121 :
```

2. That you have the [bash script](https://github.com/mhanes03/Simulating-low-energy/blob/main/bash/copy_files.sh) that copies the files, and that you have the files. The files in the bash script were the beam file, input file and the magnetic field map, and so these are relevant to your simulation. Also can just remove the files from the script if you don't want a beam or fieldmap file. Also make sure that the path for calling bash script is correct for where your bash script is. 

```bash
cp ../beam.txt .
cp ../input.g4bl .
cp ../HIFI_2D_symm.BLFieldMap .

```
```python
bash = subprocess.Popen('bash ~/bash/copy_files.sh', shell=True)
```

3. The bounds are the range that you want to explore, this is outside of the function. 

```python
# bounds controls what parameters are optimised 
bounds = [(0.5,0.9)]
```

4. Make sure that in your input file the parameter you have as the bounds is set as param -unset and not just param otherwise you won't be able to change it. So make sure any of the parameters in the snippet below have been set correctly in the input file. 

```
g4_calc = subprocess.Popen(fr'apptainer run --app g4blmpi ~/g4blmpi_muoncooling_20250821.sif 16 input.g4bl E_field_magnitude={bounds[0]} > g4_out', shell=True)
```

## Full script 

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
param_to_be_optimised_1 = 'paschen_factor'

with open(file_name, 'a') as f:
		f.write('#'+ param_to_be_optimised_1 + ' ' + 'volt' + ' ' + 'N_eqm' +  ' ' + 'N_less' + ' ' + 'N_high' +  '\r\n')
f.close()

###################### running g4 and calculating number of muons E > 10 keV #############

def func_g4(bounds):
	# runs g4beamline from python

	# for Helium 
	a = 2.8 
	b = 77 

	# mbar to Torr
	p = 125/1.333

	# cm
	d = 4

	V_breakdown = paschen(a, b, p*d)

	# convert to MV/m
	V_breakdown = V_breakdown/(d*1e-2)

	volt = bounds[0]*V_breakdown

	path = fr'/mnt/ceph/home/mh1163604/experiment/optimise_4cm_200/different_pressures_optimisations/125mbar/volt_{str(volt)}'
	path_main = '/mnt/ceph/home/mh1163604/experiment/optimise_4cm_200/different_pressures_optimisations/125mbar/'

	if os.path.exists(path) == True :
		os.chdir(path)
	else :
		os.mkdir(path)
		os.chdir(path)

	bash = subprocess.Popen('bash ~/bash/copy_files.sh', shell=True)

	bash.communicate()

	g4_calc = subprocess.Popen(fr'apptainer run --app g4blmpi ~/g4blmpi_muoncooling_20250821.sif 16 input.g4bl E_field_magnitude={volt} > g4_out', shell=True)
	print ("g4 running simulation")
	
	# waits for the simulation to be finished 
	g4_calc.communicate()

	file = 'Z-10.txt'

	if os.path.getsize(fr'/mnt/ceph/home/mh1163604/experiment/optimise_4cm_200/different_pressures_optimisations/125mbar/volt_{str(volt)}/{file}') == 121 :
		N = 0 
		N_eqm = 0 
		N_less = 0
		os.chdir(path_main)

		unique = []
	else: 
		file = 'Z-10.txt'
		x,y,z,Px,Py,Pz,t,PDGid,EventID,TrackID,ParentID,Weight,Bx,By,Bz,Ex,Ey,Ez,ProperTime,PathLength,PolX,PolY,PolZ,InitX,InitY,InitZ,InitT,InitKE= np.loadtxt(file, unpack=True)
		E = (Px**2 + Py**2 + Pz**2)/(2*105.66)
		plots = subprocess.Popen('bash ~/bash/plots.sh', shell=True)

		plots.communicate()

		E_mean = 0.0002
		spread = 0.14 
		std = E_mean*spread

		E_low = E_mean - 3*std
		E_high = E_mean + 3*std 

		N_less = (E < E_low).sum()
		N_high = (E > E_high).sum()

		N = N_less + N_high

		# captured muons 
		N_eqm = len(E) - N
		
		file_two = 'Z-10_less_500.txt'
		x,y,z,Px,Py,Pz,t,PDGid,EventID,TrackID,ParentID,Weight,Bx,By,Bz,Ex,Ey,Ez,ProperTime,PathLength,PolX,PolY,PolZ,InitX,InitY,InitZ,InitT,InitKE= np.loadtxt(file_two, unpack=True)

		unique = np.unique(EventID)
		os.chdir(path_main)

	with open(file_name, 'a') as f:
		f.write(str(bounds[0]) + ' ' + str(volt) + ' ' + str(N_eqm) + ' ' +  str(N_less) + ' ' + str(N_high) +  ' ' + str(len(unique)) + '\r\n')
	f.close()

	return N

##################### running optimisation ###############################################

# bounds controls what parameters are optimised 
bounds = [(0.5,0.9)]

# carries out the optimisation 
result = differential_evolution(func_g4, bounds)


print(result)

```