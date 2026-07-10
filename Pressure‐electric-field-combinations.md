## 100 mbar electric field options 

* Below shows the energy distribution for each of the voltages between 0.074 and 0.1 MV/m taken at z = - 10 mm which is 10 mm away from the downstream electrode.
* The time distribution for the same voltages below at z = - 10 mm.
* Can see that the 0.1 and 0.09 MV/m have the similar peak time and same for 0.074 and 0.08 MV/m 
* This relation between the voltages for the energy distribution because 0.1 and 0.09 MV/m have smaller low energy peaks and the higher peak is shifted to a higher energy than 0.074 and 0.08 MV/m 

| Voltage (MV/m) | Voltage (kV) | Paschen factor |
| -------- | -------- | ----- |
| 0.074  | 2.96 | 0.67 | 
| 0.08 | 3.20 | 0.72 | 
| 0.09 | 3.60 | 0.81 | 
| 0.1 | 4.00 | 0.90 | 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/cb420165-17fe-484b-9697-1cf09f6bd170" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/64b38039-63ed-415e-bd08-1d5113800bf9" />

### 100 mbar options in kV

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/b2519d78-648d-4751-b545-db8ce7e9fd99" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/8a73aa15-829a-48f2-a319-8d518546b464" />

### Asymmetry plots

<img width="250" height="175" alt="image" src="https://github.com/user-attachments/assets/4e58ccc8-2f7a-4e9c-9e97-b1ffbf42f203" />
<img width="250" height="175" alt="image" src="https://github.com/user-attachments/assets/156115d0-8284-408c-87b9-bdba2ab3a5ae" />
<img width="250" height="175" alt="image" src="https://github.com/user-attachments/assets/0a525dd6-ec40-4ec4-9cd7-cb4e4e8e85db" />

<img width="250" height="175" alt="image" src="https://github.com/user-attachments/assets/3927adec-d183-4461-a099-78e14b4008cc" />
<img width="250" height="175" alt="image" src="https://github.com/user-attachments/assets/adce3f81-0e74-4e9e-953c-d8354aa35ead" />
<img width="250" height="175" alt="image" src="https://github.com/user-attachments/assets/0c147e0e-b09d-4ff0-a767-fdafbe46c2d3" />



## Optimiser for different density and field options 

* Using python optimiser to find different field and density options, defining the efficiency by the number of unique entries at z = - 10 mm for all muons less than 500 eV
* Running for Paschen factors between 0.6 and 0.9 and pressures between 100 and 250 mbar 

<details>

<summary>optimiser.py</summary>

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
p = 5/1.333

# cm
d = 100

V_breakdown = paschen(a, b, p*d)
print("Breakdown voltage for p =", p*1.333,"mbar", "and d =", d, "cm is",V_breakdown, "V")

######################## setting up file ################################################

file_name = 'optimisation_trail.txt'
param_to_be_optimised_1 = 'acc_paschen_factor'
param_to_be_optimised_2 = 'density_factor'
param_to_be_optimised_3 = 'volt'

with open(file_name, 'a') as f:
		f.write('#'+ param_to_be_optimised_1 + ' ' + param_to_be_optimised_2 + ' ' + 'volt' + ' ' + 'density' + ' ' + 'pressure' + ' ' + 'N_not_eqm' +  ' ' + 'N_less_eqm' + ' ' + 'N_eqm' + ' ' + 'less_500eV_unique_event' '\r\n')
f.close()

###################### running g4 and calculating number of muons E > 10 keV #############

def func_g4(bounds):
	# runs g4beamline from python
	density = bounds[1]*1.6E-4

	a = 2.8 
	b = 77 
	d = 4

	R = 82.056
	T = 290
	M = 4.002602

	p = (density*R*T)/M
	p = p*760

	print(bounds[0],paschen(a, b, p*d))
	voltage = bounds[0]*paschen(a, b, p*d)

	# conver to MV/m
	voltage = voltage/(d*1e-2)

	path = fr'/home/mh1163604/experiment/optimise_4cm_200/volt_{str(voltage)}_density_{str(density)}'
	path_main = '/home/mh1163604/experiment/optimise_4cm_200/'

	if os.path.exists(path) == True :
		os.chdir(path)
	else :
		os.mkdir(path)
		os.chdir(path)

	bash = subprocess.Popen('bash ~/bash/copy_files.sh', shell=True)

	bash.communicate()

	g4_calc = subprocess.Popen(fr'apptainer run --app g4blmpi ~/g4blmpi_muoncooling_20250821.sif 16 input.g4bl E_field_magnitude={voltage} He_density={density} Pressure={p/760} > g4_out', shell=True)
	print ("g4 running simulation")
	
	# waits for the simulation to be finished 
	g4_calc.communicate()

	# to calculate the energy of all the muons from a chosen zntuple
	file = 'Z-10.txt'
	#x,y,z,Px,Py,Pz,t,PDGid,EventID,TrackID,ParentID,Weight= np.loadtxt(file, unpack=True)
	x,y,z,Px,Py,Pz,t,PDGid,EventID,TrackID,ParentID,Weight,Bx,By,Bz,Ex,Ey,Ez,ProperTime,PathLength,PolX,PolY,PolZ,InitX,InitY,InitZ,InitT,InitKE= np.loadtxt(file, unpack=True)
	E = (Px**2 + Py**2 + Pz**2)/(2*105.66)

	plots = subprocess.Popen('bash ~/bash/plots.sh', shell=True)

	plots.communicate()
	
	os.chdir(path_main)

	E_mean = 0.0002
	spread = 0.14 
	std = E_mean*spread

	E_low = E_mean - 3*std
	E_high = E_mean + 3*std 

	N_less = (E < E_low).sum()
	N_high = (E > E_high).sum()

	N = N_less + N_high

	N_eqm = len(E) - N

	file_two = 'Z-10_less_500.txt'
	x,y,z,Px,Py,Pz,t,PDGid,EventID,TrackID,ParentID,Weight,Bx,By,Bz,Ex,Ey,Ez,ProperTime,PathLength,PolX,PolY,PolZ,InitX,InitY,InitZ,InitT,InitKE= np.loadtxt(file, unpack=True)

	unique = np.unique(EventID)

	with open(file_name, 'a') as f:
		f.write(str(bounds[0]) + ' ' + str(bounds[1]) + ' ' + str(voltage) + ' ' + str(density) + ' ' + str(p/760) + ' ' + str(N) + ' ' + str(N_less) + ' ' + str(N_eqm) +  ' ' + str(unique) + '\r\n')
	f.close()

	return N

##################### running optimisation ###############################################

# bound one be the paschen factor voltage/breakdown_voltage
# bound two to be the density factor density/1bardensity

# bounds controls what parameters are optimised 
bounds = [(0.6, 0.9), (0.1, 0.25)]

# carries out the optimisation 
result = differential_evolution(func_g4, bounds)


print(result)


```

</details>

* These are the initial plots after some of the runs from the optimiser 
* Can see there are immediately candidates that cannot be used because they are above 6 kV which is the maximum of the power supply

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/55f8318a-9fce-4082-804e-f8001f8350be" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/87227248-fd3b-4dfa-b204-1ff1eb1cd1a8" />


### More runs

* The Paschen factors are higher for the higher pressure values which is as expected 
* From the efficiency versus voltage plot coloured by density factor we can see that the power supply may not be able to establish an equilibrium for a pressure greater than 200 mbar because most are above 6 kV which is the maximum the supply can produce.
* Between 100 and 150 mbar looks to be more achievable to still have the same equilibrium. For the higher fields the target equilibrium may need to be lower but this may make it harder to establish an equilibrium. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/eb4722d7-8748-47d1-8ed5-e68ee50d8bba" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/6a140043-3a78-4beb-8702-2d68ef5ab0eb" />

* From these runs ran the optimiser to look at 100 and 150 mbar in more detail and it looks that the there are two regions for 100 and 150 mbar and 200 and 250 mbar 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/edc51884-9204-4be5-89eb-a64fe0287376" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/9982d91c-af64-4405-b382-3b46e3cac840" />

## Optimisations at constant density values 

Table below shows the voltages for each of the Paschen factors for 100, 125 and 150 mbar that were calculated using the python script to find breakdown voltage. 

| Paschen factor | Voltage for 150 mbar (kV) | Voltage for 125 mbar (kV) | Voltage for 100 mbar (kV) |
| -------- | -------- | ----- | --- |
| 0.5  | 3.09 | 2.66 | 2.22 |
| 0.6 | 3.71 | 3.19 | 2.66 |
| 0.7 | 4.33 | 3.72 | 3.11 |
| 0.8 | 4.94 |  4.26  | 3.55  |
| 0.9 | 5.56 | 4.79 | 4.00 |
| 1.0 | 6.18 | 5.32  |  4.44  |

* From the optimisations decided that should look at between 100 and 150 mbar in more detail because of the constraint of the power supply which is 6 kV 
* Sampled 100, 125 and 150 mbar to see how it changes for the change in density 

<img width="1042" height="661" alt="image" src="https://github.com/user-attachments/assets/8d3d9080-556e-45f3-ad28-c9560aeaa347" />

### More runs 

<img width="957" height="585" alt="image" src="https://github.com/user-attachments/assets/00ae9602-562b-4844-8152-c794647b54fa" />

# From the optimiser 

* The energy and time distributions shown below are taken for fields of Paschen factors 0.5, 0.6, 0.7 and 0.8 for 100, 125 and 150 mbar. Chose these Paschen factors because want to stay away from the breakdown voltage enough and so didn't look above 0.8. 
* The equilibrium values achieved by each pressure look to be similar, increasing closer to a peak value of approximately 150 eV. This will because the pressures are similar and so are the voltage and so will be reaching equilibrium at the same points on the stopping curve.
* The peak at a lower energy of approximately 0.5 eV decreases in amplitude as the field increases 
* This corresponds to the time distribution peak decreasing as the field increases

## 100 mbar electric field options from optimisation 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/e2e11c29-035a-4bce-90c6-04950d004b16" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/a40ab6c1-57f4-4515-af00-c2085f3b3980" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/83776bb9-7784-4f3b-9581-696a2eb1bef0" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/936098eb-56ba-4ed2-83a9-7acf0fb5c08d" />

## 125 mbar electric field options

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/10670b89-bab6-4d02-8626-6b174a90a5b1" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/df6aabc0-af86-489e-b01d-de7d4a97876f" />

## 150 mbar electric field options

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/e77973f3-862c-4b8a-8389-8daff7f21973" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/d682e7cc-3912-4872-949e-910036aea96a" />

## Asymmetry plots 

* Plotted 0.5 and 0.6 Paschen factors together with no field in the first set 
* Second set are 0.7 and 0.8 Paschen factors with no field 

### Asymmetry plots 100 mbar

<img width="250" height="175" alt="image" src="https://github.com/user-attachments/assets/5d52290e-a66f-47d4-87fa-b1afc321cd0c" />
<img width="250" height="175" alt="image" src="https://github.com/user-attachments/assets/74bf7571-7d25-49e9-920d-9eaf7f3f4402" />
<img width="250" height="175" alt="image" src="https://github.com/user-attachments/assets/1b77a253-8dcc-48e3-8bfe-dbf9320a783c" />

<img width="250" height="175" alt="image" src="https://github.com/user-attachments/assets/770ec9cd-9f44-4633-b74a-64db4e455c88" />
<img width="250" height="175" alt="image" src="https://github.com/user-attachments/assets/dc8277a2-40d8-4f61-be63-db8c12907520" />
<img width="250" height="175" alt="image" src="https://github.com/user-attachments/assets/f76a25c0-d210-4010-be49-b85da0b96ede" />

### Negative fields 

<img width="250" height="175" alt="image" src="https://github.com/user-attachments/assets/d7aace8b-2b4a-4569-a622-321595b06174" />
<img width="250" height="175" alt="image" src="https://github.com/user-attachments/assets/bc0b7986-e6ad-4e4c-ae67-e81bbe120c6c" />
<img width="250" height="175" alt="image" src="https://github.com/user-attachments/assets/e200a4ea-c6de-4ebc-b7d7-e43113ccfc03" />

<img width="250" height="175" alt="image" src="https://github.com/user-attachments/assets/cb68502b-ed46-441f-bb92-ffe3e0413e53" />
<img width="250" height="175" alt="image" src="https://github.com/user-attachments/assets/eab28e8e-fb6b-4244-868a-4f7c1ee1fb7a" />
<img width="250" height="175" alt="image" src="https://github.com/user-attachments/assets/00247632-ef73-43f0-9843-e98c2704777b" />


### Asymmetry plots 125 mbar

<img width="250" height="175" alt="image" src="https://github.com/user-attachments/assets/34df8c00-7a50-47a4-a53f-8434e6801fb0" />
<img width="250" height="175" alt="image" src="https://github.com/user-attachments/assets/3be51829-af83-4a78-ab13-731f4e302200" />
<img width="250" height="175" alt="image" src="https://github.com/user-attachments/assets/22125162-095e-4421-acc5-0f4ff974820e" />

<img width="250" height="175" alt="image" src="https://github.com/user-attachments/assets/aa20ad14-d612-4978-8b2f-97e36eebc0da" />
<img width="250" height="175" alt="image" src="https://github.com/user-attachments/assets/50c69a50-37de-405a-9a3f-5d349d64658f" />
<img width="250" height="175" alt="image" src="https://github.com/user-attachments/assets/b0db041e-7070-4cac-8f70-b1b3b7a814c2" />

### Negative fields 

<img width="250" height="175" alt="image" src="https://github.com/user-attachments/assets/a02c861b-0446-4c37-a2d3-6be207c7a866" />
<img width="250" height="175" alt="image" src="https://github.com/user-attachments/assets/2f621b25-dc03-4217-9fba-653e7f8f9287" />
<img width="250" height="175" alt="image" src="https://github.com/user-attachments/assets/c3de22f4-fe0a-4307-b57f-b1997f9fd754" />

<img width="250" height="175" alt="image" src="https://github.com/user-attachments/assets/db4c21a1-2c65-4072-b330-4547563670f1" />
<img width="250" height="175" alt="image" src="https://github.com/user-attachments/assets/7e91bf48-bccc-4dd9-9b47-b5b38bcc0e17" />
<img width="250" height="175" alt="image" src="https://github.com/user-attachments/assets/2d6aa556-302f-4a1f-8672-1ba89ed73bfd" />


### Asymmetry plots 150 mbar 

<img width="250" height="175" alt="image" src="https://github.com/user-attachments/assets/42e1436c-acb7-4a3f-9681-d6859b29fc77" />
<img width="250" height="175" alt="image" src="https://github.com/user-attachments/assets/44291b0e-a4da-4040-8aff-6e8e9aec0347" />
<img width="250" height="175" alt="image" src="https://github.com/user-attachments/assets/ec7b8161-4993-4dcd-b659-79f1be9ca36a" />


<img width="250" height="175" alt="image" src="https://github.com/user-attachments/assets/746090ce-65da-4052-aea1-57194ab60250" />
<img width="250" height="175" alt="image" src="https://github.com/user-attachments/assets/a91edd40-026d-4dcd-b92e-17a89bfad99d" />
<img width="250" height="175" alt="image" src="https://github.com/user-attachments/assets/1429e0e0-7155-403f-a211-41eb11cb5db9" />


### Negative fields 

<img width="250" height="175" alt="image" src="https://github.com/user-attachments/assets/08abdfaf-97de-4fe0-bd12-64dd836a59f7" />
<img width="250" height="175" alt="image" src="https://github.com/user-attachments/assets/7a4310cb-9bc9-49e9-89e4-6dbc87eef3b8" />
<img width="250" height="175" alt="image" src="https://github.com/user-attachments/assets/bb4260e6-33b3-4775-b6dc-a0945272441c" />

<img width="250" height="175" alt="image" src="https://github.com/user-attachments/assets/477c5f2e-5bc1-452d-9c45-9aca2fad10c1" />
<img width="250" height="175" alt="image" src="https://github.com/user-attachments/assets/429c900e-5354-459c-addb-cfa44c0b562e" />
<img width="250" height="175" alt="image" src="https://github.com/user-attachments/assets/48779967-723c-4ec7-8b80-23c02dcd049e" />


## Choosing combinations 

* To pick the desired combinations of pressure and electric fields will plot the absolute difference between the asymmetry value for no electric with the asymmetry value for certain electric field option
* Will do this for each 500 ns bin and each voltage 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/91b4c44b-644e-4513-8923-33f637b2904d" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/5e2358f2-3a95-447f-bd93-8dcf81ebfe6a" />

### 100 mbar 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/73885989-ffa5-4b48-b57a-d0eeb19a222f" />

### 125 mbar 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/720f5519-96b9-458f-8fc5-c13dfda355cc" />

### 150 mbar 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/a95a83d1-264f-45fe-a34e-cc9f289e3092" />




