## Increasing pressure 

* Want to see the upper limit of pressures that can still reach an equilibrium 
* Chose to see if could establish an equilibrium with 1 bar of helium first 

## 200 eV 

### First attempt 
For the 200 eV equilibrium calculated the electric field to be 1.24 MV/m by using the stopping power that achieved 200 eV equilibrium in other simulations - 64.2 $MeV \ cm^{2}/g$

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/f72c1025-af4c-4ad8-9f7e-9e542f5645b6" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/b386ca84-1c24-483f-b74f-1f0a5dfef76b" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/12019f22-43b2-45c6-ba30-49ab47986297" />

### Using bash script 

In the bash script used the stopping power 74.67 $MeV \ cm^{2}/g$ because this is the ratio without effective charge at 200 eV ~ 0.94.

<details>

<summary>sample_pressures.sh</summary>



```bash

pressure="50 250 500 750 1000"

for press in $pressure
do 
   mkdir $press

   cp input.g4bl ./$press

   cd $press

   atm_press=$press/1013

   rho=$atm_press*4/23780

   # stopping power for ~ 200 eV 
   S=74.67 
   efield=$S*$rho*100

   apptainer run --app g4blmpi ~/g4blmpi_muoncooling_20250821.sif 16 input.g4bl E_field_magnitude=$efield He_density=$rho > g4_out

   mkdir zntuples
   mv Z* zntuples

   gnuplot ~/gpls/energy_distributions/energy_distr.gpl

   cd ..

done 

```

</details>

| Voltage (MV/m) | Pressure (mbar) | $V/V_{B}$ |
| -------- | -------- | ----- |
| 1.24 | 1000 | 1.2 |
| 0.93 | 750 | 1.1 |
| 0.62 | 500 | 1.1 |
| 0.31 | 250 | 1.0 |
| 0.062 | 50 | 0.78 |

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/96626a27-c9a3-4d28-8083-a418f58083d6" />

* As pressure increases the time to reach equilibrium increases, and the time spread 
* The energy distribution remains similar 

### 1 bar 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/c91e6996-0207-4120-9e85-522f62769275" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/17aef45a-a713-4b39-9272-0740870eab9b" />

<img width="434" height="278" alt="image" src="https://github.com/user-attachments/assets/2d2abe30-0d70-4bca-a65d-90a177837329" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/81ec07c8-818e-4ef6-a2a4-779b6a351cdf" />


### 750 mbar 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/125d9670-294f-4fed-8845-b967779b8526" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/085be041-f3b0-4835-aedc-27d5822527bd" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/a7bc349c-105d-48dc-829d-b51bc0247e0b" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/aa8282af-d267-49b7-ab05-9372c439871c" />

### 500 mbar 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/856f9cbb-6eb0-4ec6-8ed7-126155fbc1e9" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/6f7d80bc-128a-4e00-a6fc-69639e1c9600" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/32615caa-c629-4da4-b247-8a05aa3fa73c" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/d325a6e0-4513-4081-9dab-48b59934cc1f" />


### 250 mbar 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/bb114f8c-187e-40db-87ba-f594b1e6fdeb" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/c42240a7-72b2-494e-9c7a-ba37d0711bfc" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/21b138f7-f5f3-4c50-a7be-05624ee964c7" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/ae920d19-1b18-4298-97d3-0018d839651f" />

### 50 mbar 


<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/8789f0af-8e4c-4530-a62b-a1a71730bcfc" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/37ad1ca3-68f1-445e-a12b-b6b4ebcc4b0a" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/547e2985-ce25-4da1-9a68-99417207cff9" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/df95eff0-0a49-42ad-bea3-f744bc021e86" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/bb9475b4-2760-4734-b4e1-c02738c66029" />


### Extra sampling  

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/4af4ae21-3bfd-475a-be4c-17cb5238c699" />


| Voltage (MV/m) | Pressure (mbar) | $V/V_{B}$ |
| -------- | -------- | ----- |
| 1.24 | 1000 | 1.2 |
| 0.93 | 750 | 1.1 |
| 0.62 | 500 | 1.1 |
| 0.31 | 250 | 1.0 |
| 0.19 | 150 | 0.95 |
| 0.12 | 100 | 0.86 |
| 0.062 | 50 | 0.78 |

* Sampled 100 and 150 mbar 

### 100 mbar 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/61bc6ef4-467e-489a-8bc1-ad111989cfbe" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/2527d2ba-ee98-40b6-95ca-de86b4097506" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/6af96637-f0ca-427e-973c-59a74b521976" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/5908c100-47c8-4e29-96c3-5401453d36ec" />

### 150 mbar 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/9e6d7969-25b4-47b3-8076-aacf6ebac1d8" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/ff05192f-0867-4f4c-a1ee-cf00af694675" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/81e88800-48de-464f-8d0f-0d1f2fcbe4f1" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/405d1b67-e37b-4dac-a866-bf3a1459582c" />


### 100 eV 

* First used the SRIM value for 100 eV which was 25.85 $ MeV \ cm^{2}/g $ 
* But this may have been too far from the more accurate value because the muons stopped at 30 mm 
* So will need to try with the scaled data value 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/30df283f-f028-4e8d-aa29-b2677447306d" />




## Using the optimiser to find higher pressure parameters 


### Density = 5.86 $\times 10^{-5} \ g/cm^{3}$ Volt = 0.125 MV/m 

$S = \frac{E}{\rho} = 21.3$

* Estimated to be an equilibrium of ~ 0.2 eV 
* No muons survived past 20 mm 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/49e85467-3f78-43f7-8672-01b15c4aed6b" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/4aa1d9f4-231f-42f3-8c77-bfd85571462c" />
