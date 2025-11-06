# Parameter sets 

* Parameter set one : degraders = 800, 120, 50 microns, electric fields = -3, -2, -1 MV/m

The plot below is for the stopping power of muons in copper, decided to use this plot to estimate for stopping power in mylar because the mass densities are of the same order of magnitude. 

<img width="673" height="463" alt="image" src="https://github.com/user-attachments/assets/da8bb0be-9445-4b42-98af-f3b86aa9ad99" />

Chose 120 microns because was trying to target the muons with approximately 1.5 MeV to lose about 0.5 MeV, and so using the stopping power curve above for copper was able to estimate the thickness needed to achieve this energy loss. Using the equation shown below, where S is the stopping power $\rho$ is the mass density and $\frac{dE}{dx}$ was the energy loss per unit length, for an energy of about 1.5 MeV estimated the stopping power to be approximately 20 $MeV \ cm^2/g$, this led to a thickness of 120 microns for energy loss of 0.5 MeV. 

$\frac{dE}{dx} = S \rho$

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/556b2f64-b841-499f-adf1-a9cf33c60acd" />

## Parameter set one 

This first parameter set tried to scale the electric field down as it went through each degrader, so that the lower energy muons wouldn't be turned around by the strong backwards field. 

<img width="929" height="279" alt="image" src="https://github.com/user-attachments/assets/52160435-6ec5-478a-ac0d-206fcc362c48" />

* Electric fields = -3, -2, -1 MV/m 
* Degraders = 800, 120, 50 microns 
* Pressure = 5 mbar
* Temperature = 290 K 

## z = 10 mm (after first degrader)

This distribution shows the distribution after the 800 micron degrader, that will then have the -3 MV/M electric field applied to it in an attempt to reduce the energy so that the mean energy is closer to 1.5 MeV. This is so that the 120 micron degrader will impact the mean to lower it by approximately 0.5 MeV. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/fd77fed0-2346-40f8-8e51-30ed33053017" />


## z = 120 mm (after second degrader)

This shows the distribution after the 120 micron degrader, which seems to have targeted the distribution as expected, and from the number of muons plot it appears that only 3000 muons were lost, and so still have approximately 70 % of the muons. For muons with energy close to 0.5 MeV this thickness of degrader was too thick and would have stopped them and so these 3000 muons could be muons with this energy range because after estimating how much energy they would lose in a degrader this thick from the stopping curve it was approximately 0.66 MeV. Some of these muons may have made it through but were affected by the e-field and so are going backwards, as there is a smaller peak for energies less than 0.25 MeV. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/c9c9e6ac-c7aa-41d3-965f-9b9ad1950206" />

Before the degrader, at z = 100 mm  

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/556b2f64-b841-499f-adf1-a9cf33c60acd" />


## z = 220 mm (after third degrader)

For this degrader chose to have 50 microns as this was hoping to target the muons at approximately 0.75 MeV and cause them to lose approximately 0.2 MeV, but from this it looks as though may have been too thick as many muons were lost at this degrader than the previous. Chose to target 0.75 MeV muons because from the distribution at z = 210 mm it looks like these were the middle energy muons. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/9b38c495-83d4-434a-bb2d-196258ec2d62" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/21cb7ee3-b4be-459f-9be1-d9f9ec669ab7" />


## z = 320 mm (end of the third cell)

This distribution shows the impact of the final electric field on the cell, and it seems to have slightly moved the energies down, but it looks as those some of the lower energy muons have been lost as their amplitudes seemed to have decreased, this suggests this is too much e-field at this point in the cell. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/e95a0853-0fd9-4061-841c-4a74fc099517" />

From this gif below can see that most muons are going in the correct z direction, but can see that the low energy muons, below 0.25 MeV seem to be lost from turning around after the degraders are introduced, may need a forward electric field here to push them through the degrader. Or apply a field to increase their energy so they are not lost after going through the degrader. 

![energy_distr_colour_coded](https://github.com/user-attachments/assets/80fbe0f0-b0c0-4a08-b58c-0a98c5d996b7)


## Number of muons and average energy

From the number of muons plot, can see that there is a drastic drop in the number of muons after 200 mm, suggesting the degrader here is too thick. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/2db4f050-1793-46a5-8203-e68ce4e8e17c" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/6f773467-170b-4f0b-9b61-242c25ccfe24" />

## Run two 

Decided to sample different thickness values between 10 microns and 40 microns to see if a better thickness is in this range that keeps more of the low energy muons. From this can see that 10 and 20 microns keep more of the muons and have more low energy ones for both thicknesses compared to 50 microns. As the thickness was increased, can see that number of muons dropped more for each, so 10 microns kept the most microns, this may have to do with the negative e-field right after the degrader and so may need to remove this. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/2d44a0ac-c2b5-485a-b7a8-482286bec171" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/d8c65995-b4da-4d8e-b566-42703a4684c9" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/81ea72d4-8ad2-4937-91b5-aad75164cdda" />

## With forward field 


This has a small electric field, 24 kV/m, over where the degraders are in an attempt to move some of the lower energy muons along in case more can be captured to reach the cooling cell. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/3c312c6c-0602-4a3a-8d50-219b3174292c" />


<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/fd0da3f1-8279-4892-bb8a-74267c5a0097" />


<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/eca99989-c33b-4dd5-ba73-3da78611ccc3" />


## Adding the frictional cooling cell 

To evaluate these better decided to run it with the frictional cooling cell to see how many muons actually make it to the equilibrium energy for each of the thicknesses with and without the forward field between the degraders. 

### No forward field between degraders 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/465e9f06-8ebd-46fc-bc95-760e45207a22" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/a54bf6c8-7949-4a16-92ce-40ddc944540e" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/5fab4c76-90c2-483d-a1d4-4dff3000ff3d" />


| Thickness of third degrader (microns) | Energy range | Number of entries in file |
| --------------------------------------- | ------------ | ------------------------- |
| 10 | E < 1 keV | 614 |
| 10 | E < 50 keV | 673 |
| 10 | E > 50 keV |  5256 |
| 20 | E < 1 keV | 562 |
| 20 | E < 50 keV | 624 |
| 20 | E > 50 keV | 4554 |
| 30 | E < 1 keV | 534 |
| 30 | E < 50 keV | 583 |
| 30 | E > 50 keV | 3878 |
| 40 | E < 1 keV | 502 |
| 40 | E < 50 keV | 552 |
| 40 | E > 50 keV | 3257 |
### Forward field between degraders
 
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/2536c791-610a-4849-8fd0-73836b9c3ef7" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/8d870f65-100e-428a-bc83-bb94a4f32d0b" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/12a7e70f-1e74-4f32-9fcc-e2860608e521" />


| Thickness of third degrader (microns) | Energy range | Number of entries in file |
| --------------------------------------- | ------------ | ------------------------- |
| 10 | E < 1 keV | 605 |
| 10 | E < 50 keV | 647 |
| 10 | E > 50 keV |  5410 |
| 20 | E < 1 keV | 534 |
| 20 | E < 50 keV | 582 |
| 20 | E > 50 keV | 4731 |
| 30 | E < 1 keV | 540 |
| 30 | E < 50 keV | 590 |
| 30 | E > 50 keV | 4050 |
| 40 | E < 1 keV | 468 |
| 40 | E < 50 keV | 513 |
| 40 | E > 50 keV | 3438 |


### Higher e-field between the cells 

From results above decided to increase the negative e-field between the degraders, keeping the forward between the degraders because it may be relevant with higher fields. It did also increase the number of total muons even if the ones below 1 keV decreased. The field between each degrader is -3 MV/m

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/159270ba-9259-4e56-aae4-21ce1ab4ec9f" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/6fac1204-bd02-483e-9b3b-129e5a67b5a4" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/9268edb1-c086-4c2c-ba55-16c66841cd57" />



| Thickness of third degrader (microns) | Energy range | Number of entries in file |
| --------------------------------------- | ------------ | ------------------------- |
| 10 | E < 1 keV | 955 |
| 10 | E < 50 keV | 1049 |
| 10 | E > 50 keV | 3865 |
| 20 | E < 1 keV | 842 |
| 20 | E < 50 keV | 914 |
| 20 | E > 50 keV | 3218 |
| 30 | E < 1 keV | 747 |
| 30 | E < 50 keV | 814 |
| 30 | E > 50 keV | 2637 |
| 40 | E < 1 keV | 661 |
| 40 | E < 50 keV | 718 |
| 40 | E > 50 keV | 2121 |

![energy_v_time_log_coded](https://github.com/user-attachments/assets/aebf568b-b030-45b0-ae0c-5995b053a712)

## Thinner degraders 

From above can see that the 10 micron degrader gives the best results, as it can keep more of the muons. First will run the cell without the five microns of mylar at the end to see if this degrader is necessary to achieve the frictional cooling. 

## Run one 

<img width="1159" height="219" alt="image" src="https://github.com/user-attachments/assets/c56bd7e7-4e9a-4d0a-939c-182de436b5ac" />

Has the negative E-field until the frictional cooling cell, as shown above in the diagram with the five micron degrader removed 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/55642a91-ce37-4d5a-a4a1-1315c8a97a11" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/0b16fab6-9ab3-449b-b72f-053fd07aa90b" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/ae0b94d0-afdd-422c-8e77-f6bcd4474592" />




## Run two 

<img width="932" height="224" alt="image" src="https://github.com/user-attachments/assets/13cdc8d5-0414-4f3f-ab2f-ff6963ca438b" />


## 50 microns 


### Before and after the 120 micron degrader 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/162e8536-7353-42e6-a2c0-50254458c96b" />


### Before and after the 50 micron degrader entering frictional cell

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/62add7e8-446f-46c3-b4cf-0c97ff2b36f6" />

### End of frictional cooling cell 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/8c7e6760-7c2b-4d77-8a3c-653b7150aa33" />


<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/046141cc-c6c0-4462-8148-73d5084465b4" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/c729397c-e306-4618-8c4c-532d740fb99c" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/e80dd617-de20-4b42-a364-2b88ba38b39b" />


![energy_v_time_log](https://github.com/user-attachments/assets/acbe51e3-ebd4-488a-a582-10cbf1953411)

![energy_v_time_log_coded](https://github.com/user-attachments/assets/317ba9cf-7265-45ec-91d0-20d6d92f6f65)

The data used to get the number of entries shown in the table below are for the z position 520 mm as this was the end of the cooling cell. 

| Thickness of third degrader (microns) | Energy range | Number of entries in file |
| --------------------------------------- | ------------ | ------------------------- |
| 50 | E < 1 keV | 3913 |
| 50 | E < 50 keV | 4011 |
| 50 | E > 50 keV | 2796 |


<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/16ceff49-e686-47d8-80c7-a1348d359a2a" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/95204b75-c063-4209-9374-2f648f14396a" />


## 10 microns 

### Before and after the 120 micron degrader 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/dd02b883-1507-4473-8945-4188526cb225" />


### Before and after the 10 micron degrader entering frictional cell

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/93c2d534-3c0c-48b0-96f2-d8a07ca75991" />


### End of frictional cooling cell 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/6744ab59-b6c0-456d-b380-bdf10d13d0be" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/a42038e6-e6fb-4c08-a319-49c60c32258b" />


<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/a55f9d0c-df40-4607-9fb5-935dee090335" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/61245fe7-1cb7-4439-bbff-b16b3d7f40dc" />

![energy_v_time_log](https://github.com/user-attachments/assets/bc30363b-37ba-4f57-9e2e-2a8b2e28f6c5)

![energy_v_time_log_coded](https://github.com/user-attachments/assets/f18190c0-56c2-4c2e-8bbc-cbaafaa9592c)




| Thickness of third degrader (microns) | Energy range | Number of entries in file |
| --------------------------------------- | ------------ | ------------------------- |
| 10 | E < 1 keV | 1142 |
| 10 | E < 50 keV | 1203 |
| 10 | E > 50 keV | 5669 |

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/4e846a83-edf2-42f8-a629-4d633bfa0e04" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/f18bfc60-dea9-436a-b074-fb5c7f717114" />




