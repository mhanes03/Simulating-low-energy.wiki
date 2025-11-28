# Breakdown voltage 

From the Paschen curves shown below the parameters simulated for the frictional cooling section seem to be above the breakdown voltage for low pressure helium taken from [1]. This means it won't work in practice. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/e1d411e3-8506-49bd-b7f5-d89849417169" />

1.  S. P. Das et al 2018 IOP Conf. Ser.: Mater. Sci. Eng. 410 012004

* To find approximate values of breakdown voltage found a calculator at : http://vcalc.com/wiki/EmilyB/Paschen%27s+Law 

For 5 mbar helium over 300 mm (as simulated) the breakdown calculated was 2239.47 V which is approximately what was estimated on the graph. This is lower than the simulated voltage which was 7200 V. 

## Avoiding breakdown 

To see if can achieve frictional cooling using helium will carry out below 

* Use a pencil beam set to 10 keV 
* Simulate range of pressures : 5, 10, 20 and 50 mbar and use the calculator to make sure voltage applied is less than breakdown, for distances 100 mm and 500 mm 
* Then evaluate whether equilibrium was reached 
* Initially will keep T = 290 K 


### 5 mbar 


| Pressure (mbar) | Length (mm) | Breakdown estimate (V) | Voltage to be used (kV/m) |
| --------------------------------------- | ------------ | ------------------------- | ----- |
| 5 | 100 | 1442.3  | 14 |
| 5 | 500 | 3048.6 | 6 |

### 100 mm 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/99523837-d7f1-4197-b1ff-1e9541c58410" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/5b1afe7d-7226-4073-b9af-595f703a09c1" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/630beeef-722e-48ec-a01d-ce9e61dd5989" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/0a5e856e-64b5-4c7b-8e21-8ecd85809e77" />


![energy_v_time_log](https://github.com/user-attachments/assets/2ba83cae-9c51-40dc-83cb-0ccaa9da56f1)

![energy_dist](https://github.com/user-attachments/assets/c2502d98-7592-4d5e-b891-c9f25e5cb66a)


### 500 mm 

![energy_v_time_log](https://github.com/user-attachments/assets/57a7342b-ae64-4324-8957-7f87f8ae5558)

![energy_dist](https://github.com/user-attachments/assets/7d9cf3e9-b881-4e46-9920-ef1bc1fcf7ce)



### 10 mbar 

| Pressure (mbar) | Length (mm) | Breakdown estimate (V) | Voltage to be used (kV/m) |
| --------------------------------------- | ------------ | ------------------------- | ----- |
| 10 | 100 | 1816.4 | 18 |
| 10 | 500 | 4883.2 | 9.6 |


### 20 mbar 

| Pressure (mbar) | Length (mm) | Breakdown estimate (V) | Voltage to be used (kV/m) |
| --------------------------------------- | ------------ | ------------------------- | ----- |
| 20 | 100 | 2651.1 | 26 |
| 20 | 500 | 8144.8 | 16 |


### 50 mbar 

| Pressure (mbar) | Length (mm) | Breakdown estimate (V) | Voltage to be used (kV/m) |
| --------------------------------------- | ------------ | ------------------------- | ----- |
| 50 | 100 | 4883.2 | 48 |
| 50 | 500 | 16 697.0 | 32 |
