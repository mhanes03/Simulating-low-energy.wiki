Decided to obtain the parameters for each Paschen factor that had the most muons in the energy range for the equilibrium energy. To find these parameters used the python script below. Then was able to move the plots into for these parameters into a separate folder so can check the energy distribution for each Paschen factor 

<details>

<summary>max.py</summary>


```python
import numpy as np 

for j in range(10, 31, 1):
	paschen = float(j)/10
	file = fr'Paschen{str(paschen)}.txt'
	acc_paschen_factor,density_factor,volt,density,pressure,N_not_eqm,N_less_eqm,N_eqm= np.loadtxt(file, unpack=True)

	max_in_range = np.argmax(N_eqm)

	file_2 = 'max_N_eqm_entries.txt'

	with open(file_2, 'a') as f:
		f.write(str(acc_paschen_factor[max_in_range]) + ' ' + str(density_factor[max_in_range]) + ' ' + str(volt[max_in_range]) + ' ' + str(density[max_in_range]) + ' ' + str(pressure[max_in_range]) + ' ' + str(N_not_eqm[max_in_range]) +  ' ' + str(N_less_eqm[max_in_range]) + ' ' + str(N_eqm[max_in_range]) + '\r\n')
	f.close()


```


</details>

<details>

<summary>plots.py</summary>


```python

import numpy as np 
import os
import subprocess

optimise_file = 'max_N_eqm_entries.txt'

acc_paschen_factor,density_factor,volt,density,pressure,N_not_eqm,N_less_eqm,N_eqm = np.loadtxt(optimise_file, unpack=True)

for i in volt :
	index = next(j for j, x in enumerate(volt) if x == i)
	path = fr'/home/mh1163604/low_energy/making_stopping_curves/Sandwich_in_SRIM/trim/1/chris_cooling/moving_decelerating/tuning_time_1/10_ns_reacc/using_python/dc_cell/vary_density_volt_criteon_change/volt_{str(i)}_density_{str(density[index])}'
	path_main = '/home/mh1163604/low_energy/making_stopping_curves/Sandwich_in_SRIM/trim/1/chris_cooling/moving_decelerating/tuning_time_1/10_ns_reacc/using_python/dc_cell/vary_density_volt_criteon_change/'

	os.chdir(path)

	plots = subprocess.Popen('bash ~/bash/best_plots.sh', shell=True)

	plots.communicate()

	move = subprocess.Popen('bash ~/bash/move_plots.sh', shell=True)

	move.communicate()

	os.chdir(path_main)

```


</details>


<details>


<summary>best_plots.sh</summary>



```bash

[ ! -d zntuples ] && mkdir zntuples && mv Z* zntuples

cd zntuples
cp *.pdf ..
cd .. 

```


</details>

<details>

<summary>move_plots.sh</summary>


```bash

mkdir  $(basename `pwd`)

mv *.pdf ./$(basename `pwd`)

mv $(basename `pwd`) ../best_plots

```


</details>


<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/0dce161d-da96-4180-9800-af3fd2f78ebb" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/f8413ef1-8976-4136-9869-314d10f245a5" />


Below shows the energy distribution and energy versus time plot for each Paschen factors between one and three in steps of 0.5 who had the most muons in the equilibrium energy range. The values were taken from the rounded Paschen factors and the max was found from these rounded values. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/dc6f6651-5003-4f2d-8072-071d1c8a96cf" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/55e99f52-e2fc-4480-b824-de70164124fa" />


### Paschen factor one 

| Voltage (MV/m) | Density ($g/cm^{3}$) | Pressure (mbar) | Number in range | Number below | Number above |
| -------- | -------- | ------- | ----- | ----- | -------- |
| 0.00434 | $4.21 \times 10^{-7}$ | 2.5 | 1649 | 8434 | 385 |

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/c6534ebb-e2ee-420c-bede-0625189b092d" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/74c26ee6-41b2-49f3-8155-b7ef939bfa01" />

* From the energy distribution can see that the muons have either not slowed enough or too much 
* This may be because the ratio of the electric field and density of helium are too low for the 700 eV equilibrium 

$\frac{E}{\rho} = 103.1 \ MeV \ cm^{2}/g$

* After 500 mm in the helium the muons reach an equilibrium shown below this fits with the ratio of the electric field and density shown above, 103.1 $MeV \ cm^{2}/g$, better because on the stopping curve this is a lower energy 
* But from the stopping curve it looks as though this ratio should equilibrate with the stopping power at 450 eV, 108 $MeV \ cm^{2}/g$, but from the distribution the mean energy is lower ~ 0.30 keV 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/0d34afd2-132d-4ba0-b49d-b26a2930ad62" />

### Paschen factor 1.5 

| Voltage (MV/m) | Density ($g/cm^{3}$) | Pressure (mbar) | Number in range | Number below | Number above |
| -------- | -------- | ------- | ----- | ----- | -------- |
| 0.00891 | $6.70 \times 10^{-7}$ | 4.0 | 3195 | 6121 | 0 |

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/49014878-2910-4baf-9708-239db0d4b08d" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/6fd9c994-7733-4b31-8e43-6458710754ee" />

* Can see that all muons have slowed to less than 0.7 keV but the distribution is skewed more left than wanted 

$\frac{E}{\rho} = 133.0 \ MeV \ cm^{2}/g$

* From the ratio of the electric field and the density can see that it was too low to reach 700 eV equilibrium 
* This ratio is closer to one needed for 500 eV equilibrium, 127 $MeV \ cm^{2}/g$, but the mean of the distribution is ~ 350 eV


### Paschen factor two 

| Voltage (MV/m) | Density ($g/cm^{3}$) | Pressure (mbar) | Number in range | Number below | Number above |
| -------- | -------- | ------- | ----- | ----- | -------- |
| 0.0105 | $5.91 \times 10^{-7}$ | 3.5 | 5029 | 2814 | 0 |

* All the muons have reach below 0.9 keV 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/d8297d3e-a660-4812-b836-8202d098ab7b" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/0968d46a-9596-421b-b0bc-2c42eaa43bfc" />

$\frac{E}{\rho} = 177.7 \ MeV \ cm^{2}/g$

* Can see that the ratio of the electric field and density was too low 
* This ratio is closer to between 600 eV (166 $MeV \ cm^{2}/g$) and 650 eV (187 $MeV \ cm^{2}/g$) so approximately for 625 eV 
* But the mean is ~ 430 eV 

### Paschen factor 2.5 

| Voltage (MV/m) | Density ($g/cm^{3}$) | Pressure (mbar) | Number in range | Number below | Number above |
| -------- | -------- | ------- | ----- | ----- | -------- |
| 0.0143 | $6.40 \times 10^{-7}$ | 3.8 | 5929 | 1521 | 0 |

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/f5f51f1d-e727-47e6-8b53-bb6899d2a3b9" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/40763b09-5c99-4d9a-8bde-6c95b58603f6" />

* This has all muons less than a 1 keV but the mean is lower than 0.7 eV 

$\frac{E}{\rho} = 223.4 \ MeV \ cm^{2}/g$

* This ratio is bigger than the one for 700 eV, ~ 208 $MeV \ cm^{2}/g$
* The expected energy would be between 700 eV (208 $MeV \ cm^{2}/g$) and 800 eV (253 $MeV \ cm^{2}/g$) but the mean is ~ 500 eV 

### Paschen factor three 

| Voltage (MV/m) | Density ($g/cm^{3}$) | Pressure (mbar) | Number in range | Number below | Number above |
| -------- | -------- | ------- | ----- | ----- | -------- |
| 0.0174 | $6.69 \times 10^{-7}$ | 4.0 | 6074 | 842 | 0 |


<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/5ecb50b0-b3e2-4c4f-b90d-6a301819862d" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/14792602-ee6f-4a58-90fe-93113d2ec3af" />

$\frac{E}{\rho} = 260 \ MeV \ cm^{2}/g$

* This ratio is bigger than the one for 700 eV equilibrium and is closer to ~ 850 eV but the mean of the distribution is 580 eV 