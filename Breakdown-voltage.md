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

## 5 mbar 

| Pressure (mbar) | Length (mm) | Breakdown estimate (V) | Voltage to be used (kV/m) |
| --------------------------------------- | ------------ | ------------------------- | ----- |
| 5 | 100 | 1442.3  | 14 |
| 5 | 500 | 3048.6 | 6 |

### 100 mm 

* Not all the muons reach the equilibrium energy estimated, looks like a small bunch exist 
* The time spread by the end of the cell is ~ 50 ns
* Majority muons are slowed from 10 keV to a distribution with mean energy ~ 3 keV most within 1 keV and 6 keV

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/a2350c49-c280-4e89-a2b0-6d913102c3fe" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/fb7784f2-45dd-4f2e-8dc3-f7fce1c48c4d" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/29409a1a-336f-41d0-9cc3-bf5f4d43791c" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/977a771c-a82e-4e1a-8eda-fbe2675ffd25" />

![energy_v_time_log](https://github.com/user-attachments/assets/ea838fdc-7062-4532-9bef-bc2c08e1c47e)

* Plot below shows the average energy versus z position, colour bar shows the number of muons
* Initially 10 000 muons simulated 
* These parameters have ~ 95 % efficiency 
* Can see that the muons do not reach equilibrium 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/20a9b4e3-fabb-4620-adb6-4edfc6fdc4be" />


### 500 mm 

* Time spread increases a lot after 100 mm 
* Takes longer the muons to reach equilibrium time spread at 250 mm is 2000 ns

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/df62b098-d0ce-4054-aebe-cccf1a976cc7" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/d417118a-9f70-4f31-b492-b04cc4865e16" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/f813732f-321e-4f85-888d-9478d0f07367" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/a114d48c-7c15-4148-81ae-c1fc6ed121ce" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/07f8381f-5cc3-424d-8326-7110a4a65bc9" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/ad5f5a96-de36-424d-a8e1-2812edd2b65e" />

![energy_v_time_log](https://github.com/user-attachments/assets/086d3204-0c31-4f98-b0b9-49e619e7f593)

* Shows average energy versus z position, colour bar shows the number of muons 
* Muons reach equilibrium energy on average 
* Has lower efficiency ~ 10 % 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/15c7ce19-3d4c-460e-9c02-2f0906065a17" />


## 10 mbar 

| Pressure (mbar) | Length (mm) | Breakdown estimate (V) | Voltage to be used (kV/m) |
| --------------------------------------- | ------------ | ------------------------- | ----- |
| 10 | 100 | 1816.4 | 18 |
| 10 | 500 | 4883.2 | 9.6 |

### 100 mm 

* Muons reached equilibrium ~ 0.2 - 0.3 eV
* Time spread of majority of muons is 500 ns  

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/e47df944-b5b3-4de0-93cb-f09dcbbd6a16" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/b12593b9-3bc0-459c-82cc-eaac8d803fe9" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/28bd048f-ffa8-4020-bd84-7c6ceaa00196" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/d586859c-3fbd-4199-9c1f-f25c7f2f8a3f" />

* Number of muons remains constant and looks like they just reached equilibrium at 100 mm 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/9aa02648-5440-4e05-8421-52b777ec6188" />

### 500 mm 

* Number of muons seems to drop quickly after 200 mm as the distributions become sparse 
* The time spread is also large ~ 2000 ns at 120 mm 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/306edb5d-0a46-4905-9d54-800d7dd75608" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/c847b650-9e33-4fe2-823d-b005ba8170a2" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/e140abaf-1e8a-468e-9b2f-c864d1fdf695" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/eb3bb106-c8b6-48c1-b741-29c82cc2cd4a" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/99aee0e6-6459-4994-b3a0-a0b8d4a2da9b" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/95c469bf-0aa7-44e4-914d-e1db4261dcf5" />

* Has very low efficiency ~ 1 %
* But the muons reach equilibrium energy on average after 200 mm 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/2e526bd8-68af-46ef-8837-5065d35a06d5" />


## 20 mbar 

| Pressure (mbar) | Length (mm) | Breakdown estimate (V) | Voltage to be used (kV/m) |
| --------------------------------------- | ------------ | ------------------------- | ----- |
| 20 | 100 | 2651.1 | 26 |
| 20 | 500 | 8144.8 | 16 |

### 100 mm 

* Reaches equilibrium quickly in 100 mm 
* Equilibrium distribution is between 0 and 0.5 keV 
* Time spread by 100 mm is ~ 1000 ns for majority of muons 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/498c8608-6410-4d04-b858-565b01c32267" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/7fddabbc-84b7-49e5-863f-633b09222b16" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/43d892ad-09c2-4ce3-9a92-8c82b413ba82" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/7ee307cf-eb78-44aa-a0dc-e461d275a755" />

* Number of muons remains relatively constant
* Looks like on average the muons reach equilibrium after 50 mm 
* Between 50 and 100 mm it looks like the distribution broadens between 0 and 0.5 keV
 
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/afc08594-6688-4963-ac42-0e7a18c3c603" />


### 500 mm 

* No muons make it to 500 mm 
* The distributions for 120 and 150 mm are between 0 and 0.3 keV 
* Time spread is ~ 2000 ns at 120 mm

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/b04d6842-2d8e-4b00-bde9-0f88ce93ca37" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/2abab429-7779-4f2b-9f78-8df46a8831ef" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/d92c60dd-7a49-419d-807c-d2ab0a4dd79b" />


***

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/6f271e44-e97a-4b88-85a3-5e0dc801f1d2" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/fa71f441-3618-424c-9168-fb0164d223fc" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/8d69dd65-4274-4ccc-985d-8d5748834885" />

* Can see number of muons drops off after 350 mm 
* Though they reach equilibrium quickly after 50 mm

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/3a3d41b6-8f76-4e5b-bf33-723fc96b5057" />


## 50 mbar 

| Pressure (mbar) | Length (mm) | Breakdown estimate (V) | Voltage to be used (kV/m) |
| --------------------------------------- | ------------ | ------------------------- | ----- |
| 50 | 100 | 4883.2 | 48 |
| 50 | 500 | 16 697.0 | 32 |


### 100 mm 

* Energy distribution remains constant between 50 and 100 mm 
* Energy between 0 and 0.3 keV 
* Time distribution after 50 mm is ~ 525 ns for the bunch and up to 2000 ns for all muons 
* After 100 mm the time spread is ~ 1000 ns 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/a9f9c0eb-5a52-4a3a-b28c-339a6e50cefa" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/57ab4aed-45fc-4324-9dcd-2c2c1d4f809e" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/64c244dc-7f48-496b-a3d9-94480e244222" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/a37325ff-6975-4d36-b2bb-40801ea1fd2d" />


* On average reaches equilibrium after less than 25 mm 
* Has high efficiency ~ 90 % 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/d83da3d4-5e62-46c1-8203-13b02f228bfa" />

### 500 mm 

* Equilibrium is reached by 50 mm, distribution between 0 and 0.2 keV 
* By 120 mm have lost some muons 
* Time distribution is ~ 2000 ns at 50 mm 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/0f55e23c-9313-4a02-ae08-5be723328e2e" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/c08b8073-87b1-41a0-bd55-f0867825b59a" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/bd4479c9-71ea-41ba-b095-6f1ffb638f06" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/11f47b07-1ccc-4ee4-a8be-be3638752358" />

* Muons do not make it past 150 mm 
* The muons reach equilibrium and efficiency is ~ 90 % until 100 mm 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/70241fe4-50a8-4cfd-b9d5-4900612466c3" />
