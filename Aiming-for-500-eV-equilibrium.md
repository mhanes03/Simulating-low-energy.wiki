
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/1ba28cbb-f876-4bd1-98c6-c43e5dd774a3" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/565469b3-c927-463e-ae9a-335ac083231c" />

To calculate the stopping power that the ratio of the electric field and density of helium should reach equilibrium with the electric is converted to MV/cm and then divided by the density so that the units are correct for stopping power : $MeV \ cm^{2}/g$. The mean energy from the distribution was calculated using the python script below.

<details>

<summary>mean.py</summary>


```python
import numpy as np 

file = 'Z300.txt'

x,y,z,Px,Py,Pz,t,PDGid,EventID,TrackID,ParentID,Weight= np.loadtxt(file, unpack=True)
E = (Px**2 + Py**2 + Pz**2)/(2*105.66)
E = E[~np.isnan(E)]
mean = np.mean(E)

print('mean at 300 mm', mean)



```


</details>


### Paschen factor one 


| Voltage (MV/m) | Density ($g/cm^{3}$) | Pressure (mbar) | Number in range | Number below | Number above |
| -------- | -------- | ------- | ----- | ----- | -------- |
| 0.00586  | $6.42 \times 10^{-7}$ | 3.8 | 3474 | 6452 | 0 |

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/c6213415-05d9-47e6-b8bc-9d70da8adc16" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/72d4115e-561f-4863-9277-2e7166a54a5a" />

$\frac{E}{\rho} = 91.3 \ MeV \ cm^{2}/g$

* Stopping power at 400 eV is 90.5 $MeV \ cm^{2}/g$
* Mean value at 300 mm is ~ 240 eV 
* This has reached a lower than the desired equilibrium energy

### Paschen factor 1.5 


| Voltage (MV/m) | Density ($g/cm^{3}$) | Pressure (mbar) | Number in range | Number below | Number above |
| -------- | -------- | ------- | ----- | ----- | -------- |
| 0.00812  | $5.93 \times 10^{-7}$ | 3.5 | 6270 | 2823 | 11 |


<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/98d2c451-4224-4c84-a5ac-33db2c05c715" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/ff34cceb-130a-4f5e-8049-65c7ee07f78e" />

$\frac{E}{\rho} = 62.6 \ MeV \ cm^{2}/g$

* This is closest to the stopping power at 325 eV which is 66.4 $MeV \ cm^{2}/g$
* Mean value is ~ 350 eV which is very close to the stopping power estimate 
* But it is lower than the desired 500 eV 

### Paschen factor two 


| Voltage (MV/m) | Density ($g/cm^{3}$) | Pressure (mbar) | Number in range | Number below | Number above |
| -------- | -------- | ------- | ----- | ----- | -------- |
| 0.0111  | $6.30 \times 10^{-7}$ | 3.7 | 6780 | 1336 | 41 |

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/9441a149-af14-446a-a497-308f32ab85ce" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/bb73f69c-51dc-4855-b27b-7b82407b3458" />

$\frac{E}{\rho} = 176.2 \ MeV \ cm^{2}/g$

* This is closest to the stopping power ~ 625 eV 
* Mean energy is ~ 425 eV 
* This is close to the desired mean of 500 eV 

### Paschen factor 2.5

| Voltage (MV/m) | Density ($g/cm^{3}$) | Pressure (mbar) | Number in range | Number below | Number above |
| -------- | -------- | ------- | ----- | ----- | -------- |
| 0.0323  | $1.85 \times 10^{-6}$ | 11 | 6705 | 1410 | 31 |


<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/07e67fa4-f66b-4b76-8a09-d5ce1ba12831" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/36120d1d-7e37-42a8-8607-80a016d470f6" />

$\frac{E}{\rho} = 174.6 \ MeV \ cm^{2}/g$

* Closest stopping power is ~ 625 $MeV \ cm^{2}/g$
* The mean energy is 425 eV 

### Paschen factor three

| Voltage (MV/m) | Density ($g/cm^{3}$) | Pressure (mbar) | Number in range | Number below | Number above |
| -------- | -------- | ------- | ----- | ----- | -------- |
| 0.0535  | $2.83 \times 10^{-6}$ | 17 | 6656 | 1034 | 98 |

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/2a53eeaa-a4f5-4129-8762-a64b35d4ab03" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/3143d0e5-c92a-4681-afe2-615794a8e83c" />

$\frac{E}{\rho} = 189.0 \ MeV \ cm^{2}/g$

* This is closest to the stopping power at 650 eV 
* Mean energy is ~ 450 eV 
