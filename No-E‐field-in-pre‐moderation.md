# Cooling cell 

* This is the cooling cell produced using mylar degraders : 800, 100 and 50 microns 
* With a strong 3 MV/m opposing electric field in pre-moderation over 200 mm 
* And 24 kV/m over the frictional cell which is 300 mm long 
* There is positive e-field over the 100 micron of 24 kV/m over 10 mm. And 48 kV/m over 10 mm for 50 micron degrader 

<img width="1310" height="429" alt="image" src="https://github.com/user-attachments/assets/19ecc587-85f1-45e0-b99c-1ec27469681d" />

The stopping power from the helium that the 24 kV/m electric field was used to balance with approximately $300 \ MeV \ cm^{2}/g$ stopping power from the helium. This corresponds to approximately 0.7 - 0.8 keV equilibrium energy as shown in the stopping curve below. 

<img width="646" height="497" alt="image" src="https://github.com/user-attachments/assets/b02cd23b-c1f0-4654-8049-68c7acd8b5a6" />

* Shows distribution over frictional cell for all the muons reaching equilibrium energy 
* And each of the distributions after the degraders shown in the diagram, this was done to move the muons along the stopping curve so that they would be accepted by the frictional cooling cell 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/9a2e0c49-8238-4686-bb1a-9ca633b788e1" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/b234b5e1-6a1b-459c-9c3d-756da509bddb" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/c27424d2-c75a-424f-b54e-c838d41bdfb4" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/fea2c588-c815-4ca3-8e90-945cd8d48d11" />

The input file used for these simulations is shown below 

<details>

<summary>input.g4bl</summary>


```
physics muCool list=0 disable=Decay

trackcuts keep=mu+ maxTime=1e+9 steppingVerbose=1

param epsMax=1e-3

**********************************Parameters******************************************

param for_file=0

************************************Gas cell*******************************************
* cell dimensions in mm defined, and He-4 gas parameters defined

# how far from the start of the world the gas cell will begin
param cell_start=10.0

# length and radius dimensions
param -unset cell_length=1000.0
param -unset cell_radius=40.0

# Gas constant cm3*atm/K/mol
param R=82.056

# mass and temperature of He-4
param MHe=4.002602
param He_temp=290

# 60 mbar, converted to atm 
param -unset Pressure=5/1013 
param He_density=($Pressure*$MHe)/($R*$He_temp)

*****************************Fields*************************************************

# magnetic fields
param sol_inner_R=$cell_radius+0.1 
param sol_outer_R=$sol_inner_R+2

# electric field / MV/m
param -unset E_field_magnitude_back=3
param -unset E_field_magnitude_back2=3
param -unset E_field_magnitude_back3=3

param -unset factor_back=0.5
param -unset position_back=$cell_start+($cell_length*$factor_back)
param -unset field_len_back=$cell_length-($position_back-$cell_start)

# electric field / MV/m
param -unset E_field_magnitude_for=0.024

param -unset factor_for=0.5
param -unset position_for=$cell_start+($cell_length*$factor_for)
param -unset field_len_for=$cell_length-($position_for-$cell_start)

****************************Placing the gas cell*************************************

# define He-4 gas at some density and temperature
material He Z=2 A=$MHe state=g density=$He_density temperature=$He_temp pressure=$Pressure

# creating the gas cell and placing the cell
tubs gas_cell outerRadius=$cell_radius length=$cell_length*0.1 material=He color=0,1,0
place gas_cell z=$cell_start+(($cell_length*0.1)*0.5)

# creating the gas cell and placing the cell
tubs gas_cell_three outerRadius=$cell_radius length=$cell_length*0.1 material=He color=0,1,0
place gas_cell_three z=162

# creating the gas cell and placing the cell
tubs gas_cell_two outerRadius=$cell_radius length=$cell_length*0.3 material=He color=0,0,1
place gas_cell_two z=364


*******************************Degrader parameters**************************************
* degrader thickness in mm

# in mm
param -unset degrader_thickness=0.80

param -unset degrader2_thickness=0.05

param -unset degrader3_thickness=0.1

# in K
param degrader_temp=298

# defining the degrader and placing the degrader
tubs degrader outerRadius=$cell_radius length=$degrader_thickness material=MYLAR color=1,0,0 
place degrader z=0.9*$cell_start

# defining the degrader and placing the degrader
tubs degrader_three outerRadius=$cell_radius length=$degrader3_thickness material=MYLAR color=1,0,0 
place degrader_three z=111


# defining the degrader and placing the degrader
tubs degrader_two outerRadius=$cell_radius length=$degrader2_thickness material=MYLAR color=1,0,0 
place degrader_two z=213


*****************************Fields****************************************************

************************Electric field*************************************************

fieldexpr E_backward length=$cell_length*0.1 radius=$cell_radius Ez=-$E_field_magnitude_back

fieldexpr E_backward2 length=$cell_length*0.09 radius=$cell_radius Ez=-$E_field_magnitude_back2

fieldexpr E_backward3 length=$cell_length*0.09 radius=$cell_radius Ez=-$E_field_magnitude_back3

fieldexpr E_forward length=$cell_start+$cell_length*0.3 radius=$cell_radius Ez=$E_field_magnitude_for 

fieldexpr E_forward_1 length=$cell_start radius=$cell_radius Ez=$E_field_magnitude_for 

place E_forward_1 z=210
place E_forward z=364
place E_forward_1 z=110

place E_backward z=$cell_start+($cell_length*0.1)/2
place E_backward2 z=162
#place E_backward3 z=264



*****************************Magnetic field********************************************

# defines the solenoidal field parameters, small offset used so that particle trakcs that 
# die on the solenoid are not included in the beamlossntuple

coil default material=Cu 

solenoid default alternate=1 color=0,1,0 kill=1

coil Focus1 innerRadius=$sol_inner_R outerRadius=$sol_outer_R length=$cell_length*2

# need a coil and current, coil defined above as Focus1
solenoid USFocus coilName=Focus1 current=1990 

# field lines shown in visualisation
fieldlines exit=1 center=0,0,$cell_start nLines=100

# adds the solenoid to the world
place USFocus z=($cell_length/2)+$cell_start


********************************Setting up the beam************************************

# mean momentum value chosen for Gaussian beam
param Ek=4 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-$cell_start sigmaX=5 sigmaY=5 meanMomentum=$P sigmaP=0.02*$P nEvents=10000 particle=mu+

************************Setting up the tuples*****************************************

fieldntuple field file=field z=-10,1010,10 format=ascii

**************************zntuple*****************************************************

zntuple zloop=-$cell_start:($cell_start+$cell_length):10 format=asciiExtended

***********************beamlossntuple trace profile***********************************

beamlossntuple $He_density filename=beamloss require=(z>$cell_start&&z<$cell_start+$cell_length&&(Pz*Pz+Py*Py+Px*Px)<0.0001&&PDGid==-13&&(x*x+y*y<$cell_radius*$cell_radius)) format=asciiExtended

profile filename=profile.txt particle=mu+ zloop=-$cell_start:($cell_start+$cell_length):10 coordinates=centerline

*****************************timentuples***********************************************

do tim 0 2500
  timentuple time_output file=time_output time=$tim format=asciiExtended referenceParticle=1
enddo 

```


</details>

### Efficiency 

| z (mm) | Energy range | Number of entries in file |
| --------------------------------------- | ------------ | ------------------------- |
| 220 | E < 1 keV | 4630 |
| 220 | E < 50 keV | 4673 |
| 220 | E > 50 keV | 3760 |

| z (mm) | Energy range | Number of entries in file |
| --------------------------------------- | ------------ | ------------------------- |
| 320 | E < 1 keV | 4491 |
| 320 | E < 50 keV | 4535 |
| 320 | E > 50 keV | 3757 |

| z (mm) | Energy range | Number of entries in file |
| --------------------------------------- | ------------ | ------------------------- |
| 520 | E < 1 keV | 3966 |
| 520 | E < 50 keV | 4094|
| 520 | E > 50 keV | 3750 |

## Removal of E-field in pre-moderation 

<img width="1145" height="378" alt="image" src="https://github.com/user-attachments/assets/8c376d52-3ada-41a1-8a96-f1f847853747" />

* Kept all parameters the same but removed the electric field in the pre-moderation section to see the impact this has on efficiency 
* And to see how this changes the distributions 
* Can see in the distribution for the muons reaching equilibrium there are less muons, due to smaller amplitude and less uniform distribution 
* The distributions after the degraders have a large spike at very low energies. This may not have been present in previous simulations because of the opposing e-field that would have turned them around and so would be at a higher energy but with a negative z momentum. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/fd3ac46c-045e-4e75-be9f-b9169efe7a17" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/4cffdb2b-0e9a-4ebc-9205-a5d8d7301f21" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/a3f356ea-41e4-4dcf-9c40-60678e6feb61" />

### Impact of the helium in first sandwich 

* Between 10 mm and 100 mm there is no difference between the distributions 
* The density of helium is too low to do anything to the muons between 10 mm and 100 mm 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/5f1539f1-c28e-43c2-8929-3518a7d1564c" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/5cf8a406-ab87-4e18-a6fa-4f631f284afa" />

### Impact of the helium in second sandwich 

* For the majority of the muons the helium has no effect the distribution remains the same 
* Only the muons in the large peak are stopped, this is because the stopping power for these muons will be higher and because there is no restoring electric field they are stopped 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/52dd1ccc-8957-49aa-b65a-01b1c2912fa9" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/182b5b95-0324-4219-9711-6837d426e272" />

### Efficiency 

* As expected the efficiency is lower than before 

| z (mm) | Energy range | Number of entries in file |
| --------------------------------------- | ------------ | ------------------------- |
| 220 | E < 1 keV | 1149 |
| 220 | E < 50 keV | 1171 |
| 220 | E > 50 keV | 8452 |

| z (mm) | Energy range | Number of entries in file |
| --------------------------------------- | ------------ | ------------------------- |
| 320 | E < 1 keV | 1106 |
| 320 | E < 50 keV | 1127  |
| 320 | E > 50 keV | 8452 |

| z (mm) | Energy range | Number of entries in file |
| --------------------------------------- | ------------ | ------------------------- |
| 520 | E < 1 keV | 996 |
| 520 | E < 50 keV | 1032|
| 520 | E > 50 keV | 8449 |

## Increasing the thickness of degraders with no opposing e-field 

## 120 microns instead of 100 microns 

* Changed the thickness of the second degrader as shown below to 120 microns 

<img width="1138" height="430" alt="image" src="https://github.com/user-attachments/assets/720cc4cf-c557-4c1c-b4f8-0ad5e785bd66" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/f2e3b360-aadc-41a0-9c20-63b6677ff369" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/05836e87-1cb7-4337-ba75-6aab960850c3" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/f50bc807-89f8-4d39-82b1-15f84f6ae6f5" />


## First helium sandwich 10 - 120 mm 

* Distribution is unchanged from the helium 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/c93f42a6-5682-47c1-8829-92c768df10a1" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/af4df755-6c0f-4d38-a5de-b67deff72edc" />

## Second helium sandwich 120 - 220 mm 

* Amplitude of the bar at low energies is higher than when 100 microns was used 
* But mean energy is same ~ 1.25 MeV
* The peak have interacted with the helium and are gone by 210 mm 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/52d4a6de-278c-459e-be51-b1208df2a96b" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/0d455a8f-4562-4e52-ada2-498663246dc9" />

### Efficiency 

* By 320 mm ~ 15 %
* By 520 mm ~ 13 %

| z (mm) | Energy range | Number of entries in file |
| --------------------------------------- | ------------ | ------------------------- |
| 220 | E < 1 keV | 1575 |
| 220 | E < 50 keV | 1587 |
| 220 | E > 50 keV | 7744 |

| z (mm) | Energy range | Number of entries in file |
| --------------------------------------- | ------------ | ------------------------- |
| 320 | E < 1 keV | 1534 |
| 320 | E < 50 keV | 1549 |
| 320 | E > 50 keV | 7743 |

| z (mm) | Energy range | Number of entries in file |
| --------------------------------------- | ------------ | ------------------------- |
| 520 | E < 1 keV | 1363 |
| 520 | E < 50 keV | 1411|
| 520 | E > 50 keV | 7742 |

## 60 microns instead of 50 microns 

<img width="1216" height="381" alt="image" src="https://github.com/user-attachments/assets/b5afa3ae-dd33-449f-836e-77af9e65ff96" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/8b7bc9f4-644f-4b42-af0f-213898501891" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/d82f88f1-d02c-40f1-9845-0011caea5984" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/0aadc7e8-7a41-4e68-b83b-b4d452ef00ab" />


### Efficiency 

* By 320 mm ~ 14 %
* By 520 mm ~ 13 %

| z (mm) | Energy range | Number of entries in file |
| --------------------------------------- | ------------ | ------------------------- |
| 220 | E < 1 keV | 1520 |
| 220 | E < 50 keV | 1542 |
| 220 | E > 50 keV | 8112 |

| z (mm) | Energy range | Number of entries in file |
| --------------------------------------- | ------------ | ------------------------- |
| 320 | E < 1 keV | 1491 |
| 320 | E < 50 keV | 1511 |
| 320 | E > 50 keV | 8111 |

| z (mm) | Energy range | Number of entries in file |
| --------------------------------------- | ------------ | ------------------------- |
| 520 | E < 1 keV | 1309 |
| 520 | E < 50 keV | 1363|
| 520 | E > 50 keV | 8110 |


## 120 microns and 60 microns 

<img width="1187" height="429" alt="image" src="https://github.com/user-attachments/assets/577fcfc3-0c78-49cf-913e-f157a182e004" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/4392c43b-b1e3-47c3-b314-0c633fbe0264" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/48deeafc-7dc2-4c60-8b7b-60e4a6deb062" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/a68f243c-6065-4de0-8497-a1ced43859e0" />

### Efficiency 

* By 320 mm ~ 14 %
* By 520 mm ~ 13 %

| z (mm) | Energy range | Number of entries in file |
| --------------------------------------- | ------------ | ------------------------- |
| 220 | E < 1 keV | 1520 |
| 220 | E < 50 keV | 1542 |
| 220 | E > 50 keV | 8112 |

| z (mm) | Energy range | Number of entries in file |
| --------------------------------------- | ------------ | ------------------------- |
| 320 | E < 1 keV | 1491 |
| 320 | E < 50 keV | 1511 |
| 320 | E > 50 keV | 8111 |

| z (mm) | Energy range | Number of entries in file |
| --------------------------------------- | ------------ | ------------------------- |
| 520 | E < 1 keV | 1309 |
| 520 | E < 50 keV | 1363|
| 520 | E > 50 keV | 8110 |

## Removing the E-field in the pre-moderation section and higher density helium 

* Removed the E-field from the pre-moderator stage of the cell 
* Increased the density in the pre-moderator stage to $2.41 \times 10^{-4} \ g/cm^{3}$
* Kept the degraders the same and the density in the frictional cooling section 
* Kept the E-field in the frictional cooling section the same 

<img width="1184" height="372" alt="image" src="https://github.com/user-attachments/assets/d6cf9c50-647d-4e97-a008-59a86b5789e3" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/ad3427cf-a750-47d1-9cc0-967d65598332" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/9f5575f5-3dcf-4881-a092-58068802f442" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/18d18b5e-4b34-4466-b476-619b69c9e682" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/b90543ab-aeb7-4179-bfb5-f71ffa9e5658" />

## For $E \le 1 \ keV$

| z (mm) |  Number of entries in file |
| --------------------------------------- | ------------ |
| 220 | 2108 | 
| 320 | 1968 |
| 420 | 1953 |  
| 520 | 1746 |  
