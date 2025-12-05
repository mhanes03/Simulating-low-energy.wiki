# Series of degraders in pre-moderation 

Stopping curve for positive muons on copper is shown below, will use to estimate the thicknesses of mylar to use to lose certain amounts of energy. 

<img width="673" height="463" alt="image" src="https://github.com/user-attachments/assets/da8bb0be-9445-4b42-98af-f3b86aa9ad99" />

* To see how important using helium and degraders are will just use degraders to see the difference 

## Why use multiple degraders instead of one degrader?

From the stopping curve estimated how thick the degrader would need to be take the beam from 4 MeV to 40 keV (so an energy loss of 3.96 MeV) to be 1.4 mm. Ran the simulation for a 1.4 mm degrader and 1 mm to see how effective using a thicker degrader that was estimated to be lower to the keV was. Used a stopping power estimate of 20 $MeV \ cm^{2}/g$. 

### 1.4 mm 

* Only 10 muons made it through the degrader 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/f8485e31-0ac8-4760-874e-4c28ef135842" />

### 1.0 mm 

* ~ 60 % of muons make it through 
* But the energy of the muons is not in the keV range 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/94d26d4b-43e0-400e-8238-52e03fecb13a" />


## First degrader 

* Will try optimise for different efficiencies of muons making it through the degrader : 90 %, 95 % and 99 %

For the first degrader sampled between 0.8 and 1.0 mm in steps of 0.01 mm of mylar. The thicknesses that have efficiencies greater than the efficiencies stated above are shown below.  

| Thickness (mm) | Efficiency | Mean energy (MeV) |
| ---------------------- | ------------ | ------------------------- |
| 0.84 | 99.17 | 1.57 |
| 0.90 | 95.06 | 1.29|
| 0.92 | 91.87 | 1.20 |

* Below shows the distribution from each of the thicknesses 
* Can see the distribution becomes broader as thickness is increased 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/57480fe7-de56-4bf2-8653-c6ab865a940f" />

## Second degrader 

## 0.84 mm as first degrader 

<img width="556" height="360" alt="image" src="https://github.com/user-attachments/assets/3b1339bf-05e8-4c97-b284-ab79340d924d" />

* Start with the conservative choice that keeps more than 99 % of the muons 
* Aim to get muons ~ 40 keV so from mean of 1.57 MeV need to still lose 1.53 MeV 
* Calculated the approximate degrader thickness if have three degraders that each lose 0.5 MeV each time or just one degrader that loses 1.5 MeV

Using the stopping curve above estimated the stopping power to be between 20 and 25 $MeV \ cm^{2}/g$ for muons travelling at 1.57 MeV 

* Calculated the thickness for energy loss of 0.5 MeV to be between 0.14 - 0.18 mm (using 20 and 25 $MeV \ cm^{2}/g $)
* Calculated the thickness for energy loss of 1.53 MeV to be 0.55 mm 

### 0.14 mm 

* Lowers the mean energy to ~ 0.97 MeV
* But only allows ~ 73 % of the initial 10,000 muons to pass through
* Looks like some of the muons have back scattered because there is a large peak at zero for the 20 mm distribution that was not there when only one degrader was used 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/911cf106-0655-4136-9ce8-e37751b08ca8" />

### 0.18 mm 

* Lowers the mean energy to ~ 0.86 MeV 
* But only allows ~ 55 % of the initial 10,000 muons to pass through 
* Also has a large peak at 0 MeV suggests there are muons back scattering 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/4699f2fe-015d-4a0f-8c96-bf03d9161220" />

### 0.55 mm 

* Only five muons made it through the second degrader
* Suggests this degrader is too thick and stopped the majority of the muons 
* The large spike at zero suggests there are muons that have back scattered 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/d482e8fe-0177-4036-ae5a-d779643edeb8" />

* To check if thinner degrader provide similar energy loss of ~ 0.5 MeV ran 0.1, 0.11 and 0.12 mm as shown below

### 0.1 mm 

* Tried a thinner degrader to see if got a similar energy loss but a significantly bigger number of muons making it through 
* Lowered the mean energy to ~ 1.12 MeV
* Allows ~ 87 % of the initial 10,000 muons to pass through 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/7a9b9c60-7524-497b-85a9-1c58e58e5958" />

### 0.11 mm 

* Mean energy is ~ 1 MeV
* Allows ~ 84 % of initial 10,000 muons 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/a5603f02-169a-4e0d-a4d1-fde56cb75202" />

### 0.12 mm 

* Mean energy is ~ 1 MeV after the 120 microns degrader 
* Allows ~ 81 % of initial 10,000 muons 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/c7d83810-8d41-431c-a683-a7c8e252ff8b" />

## Third degrader 

* Want to lower from 1 MeV to ~ 0.5 MeV

## 0.12 mm as second degrader 

<img width="650" height="352" alt="image" src="https://github.com/user-attachments/assets/21aaf64e-a079-4560-8ecb-1bd344d3df03" />

### 0.09 mm 

* By estimating the stopping power to be ~ 40 $MeV \ cm^{2}/g$ calculated a thickness of 0.09 mm 
* But then only 4080 muons make it through so only 40 % of the initial muons 
* The mean energy is also ~ 0.78 MeV so hasn't lowered the energy enough

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/137ed5e9-7bec-44c2-a4f5-f8a202e93800" />



## 0.18 mm as second degrader 

* Kept the 

<img width="685" height="400" alt="image" src="https://github.com/user-attachments/assets/1a2fa358-a36a-4c68-97a8-a217ba8690d5" />


### 0.05 mm 

* Moves the average energy from ~ 0.8 MeV to ~ 0.7 MeV 
* But only keeps 3256 muons 
* Can see that there seems to be a lot of low energy muons near the degrader because the spike in the zntuple closest to before the degrader 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/98350ed6-6eff-40d8-8a24-552beab4dd97" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/4df2cb79-bb84-47d1-8913-b4b94281d71e" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/1c53ecab-b244-494d-bb76-381d7c32f9bd" />


## Putting into a cooling cell 

* To compare the two sets of three degraders decided to add a frictional cooling cell to see how many are accepted 

<img width="760" height="387" alt="image" src="https://github.com/user-attachments/assets/79b1d531-4829-41b9-8715-1e2f0a642e63" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/56fcc4b5-5504-4056-9d73-ba45525391d3" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/6cd0aa9c-ba64-43c0-9908-a917516c83f2" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/4387b910-7cef-4be3-bc61-1c647841b7cb" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/84464464-5d62-4875-a9fa-7e7977deae1f" />



### Efficiency 

Used the command below to attempt to remove any repeats of the same track ID to make sure there weren't duplicates 

```
sort -u -t ' ' -k 9,9 less_1_keV_120.txt > sorted_unique_less_1_keV_120.txt
```

| z (mm) | Energy range (keV) |Entries in file | 
| ---------- | ------------ | --------------- |
| 40 | E <= 1 | 2232  |
| 40 | E <= 50 | 2256 |
| 40 | E >= 50 | 3228 |


| z (mm) | Energy range (keV) |Entries in file | 
| ---------- | ------------ | --------------- |
| 120 | E <= 1 | 2231  |
| 120 | E <= 50 | 2252 |
| 120 | E >= 50 | 3228 |


## Just two degraders 

* Wanted to see if it was more efficient to have only two degraders then enter the frictional cooling regime 
* Used 0.18 because the energy is lowered more and less muons make it through 

<img width="744" height="390" alt="image" src="https://github.com/user-attachments/assets/b7ff1940-0be4-497c-a528-db8179aabdc0" />


<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/eada022c-4f52-43b5-a9b7-1b4afa2e2d8a" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/53d146b0-ca6c-4d2a-a5e0-5e97d58eaf8e" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/1723ca0b-1bea-43a8-8658-90ab2479a6ce" />

### Efficiency 

| z (mm) | Energy range (keV) |Entries in file | 
| ---------- | ------------ | --------------- |
| 30 | E <= 1 | 4375 |
| 30 | E <= 50 | 4406 |
| 30 | E >= 50 | 5472 |


| z (mm) | Energy range (keV) |Entries in file | 
| ---------- | ------------ | --------------- |
| 120 | E <= 1 | 4369 |
| 120 | E <= 50 | 4399 |
| 120 | E >= 50 | 5472 |

## 0.92 instead of 0.84 

* Reaches equilibrium at 120 mm  

<img width="656" height="362" alt="image" src="https://github.com/user-attachments/assets/0e3fd199-72ca-42f0-8b0b-5811d8de821f" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/bb1fc2b8-bcf1-4001-82d2-5cff1406304e" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/eab6a657-8566-4f22-9da5-288d3e0d332a" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/e74a3549-e018-4336-9496-93901d0bd1d0" />

### Time distributions 

* z = 30 mm is at the beginning of the cooling cell, 60 mm is the middle and 120 mm is the end of the cell 


<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/d3fa6013-b5b0-4687-be2a-fe88f9cb5fce" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/ac5da106-154b-405a-b171-ce9c27628959" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/721c010d-38b9-48b1-b59c-2e318655f5bd" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/b674631e-cffe-48be-ac8d-8f625519dd66" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/ce59db65-eac2-4fe6-92db-38b7d2245831" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/4cb5bd88-eee3-494b-8c15-df1b37c001d6" />



* Looks to be muons are being pulled out of the degrader as the electric field begins before the degrader to check this started the electric field when the helium starts 
* Now there is only one muon less than 1 keV at 120 mm and none at 30 mm 
* Below 50 keV there were 15 at 30 mm and 17 at 120 mm 
* To see how



### Efficiency 

| z (mm) | Energy range (keV) |Entries in file | 
| ---------- | ------------ | --------------- |
| 30 | E <= 1 | 7008 |
| 30 | E <= 50 | 7024 |
| 30 | E >= 50 | 2109 |


| z (mm) | Energy range (keV) |Entries in file | 
| ---------- | ------------ | --------------- |
| 120 | E <= 1 | 6999 |
| 120 | E <= 50 | 7015 |
| 120 | E >= 50 | 2108 |

