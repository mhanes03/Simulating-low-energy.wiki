# Equal split of cell with two degraders 

<img width="796" height="277" alt="image" src="https://github.com/user-attachments/assets/4cbaa2e3-0f1f-4c15-9c81-e016dcce28c0" />

After the initial degrader of 800 microns of mylar the distribution looked as shown below, demonstrating that from the initial monochromatic 4 MeV beam half the energy was lost to the degrader.

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/0ae35b4d-298b-4c47-8b70-8ed8bdf8adf8" />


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
tubs gas_cell outerRadius=$cell_radius length=$cell_length*0.5 material=He color=0,1,0
place gas_cell z=$cell_start+($cell_length*0.5)/2

# creating the gas cell and placing the cell
tubs gas_cell_two outerRadius=$cell_radius length=$cell_length*0.5 material=He color=0,0,1
place gas_cell_two z=$cell_start*1.2+($cell_length)*0.75

*******************************Degrader parameters**************************************
* degrader thickness in mm

# in mm
param -unset degrader_thickness=0.80

param -unset degrader2_thickness=0.001

# in K
param degrader_temp=298

# defining the degrader and placing the degrader
tubs degrader outerRadius=$cell_radius length=$degrader_thickness material=MYLAR color=1,0,0 
place degrader z=0.9*$cell_start

# defining the degrader and placing the degrader
tubs degrader_two outerRadius=$cell_radius length=$degrader2_thickness material=MYLAR color=1,0,0 
place degrader_two z=$cell_start*1.1+$cell_length*0.5

*****************************Fields****************************************************

************************Electric field*************************************************
# want to have an artifical spike in the electric field at position along the cell

fieldexpr E_backward length=$cell_length*0.5 radius=$cell_radius Ez=-$E_field_magnitude_back 


fieldexpr E_forward length=$cell_start+$cell_length*0.5 radius=$cell_radius Ez=$E_field_magnitude_for 

place E_forward z=$cell_start*1.2+($cell_length)*0.75
place E_backward z=$cell_start+($cell_length*0.5)/2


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

beam gaussian beamZ=-$cell_start sigmaX=0 sigmaY=0 meanMomentum=$P sigmaP=0.*$P nEvents=10000 particle=mu+

************************Setting up the tuples*****************************************

fieldntuple field file=field z=-10,1010,10 format=ascii

**************************zntuple*****************************************************

zntuple zloop=$cell_start:($cell_start+$cell_length):10 format=asciiExtended

***********************beamlossntuple trace profile***********************************

beamlossntuple $He_density filename=beamloss require=(z>$cell_start&&z<$cell_start+$cell_length&&(Pz*Pz+Py*Py+Px*Px)<0.0000000001&&PDGid==-13&&(x*x+y*y<$cell_radius*$cell_radius)) format=asciiExtended

profile filename=profile.txt particle=mu+ zloop=-$cell_start:($cell_start+$cell_length):10 coordinates=centerline

*****************************timentuples***********************************************

do tim 0 2500
  timentuple time_output file=time_output time=$tim format=asciiExtended referenceParticle=1
enddo 

```



</details>

* Pressure = 5 mbar 
* Temperature = 290 K
* Input energy = 4 MeV monochromatic 
* First degrader = 0.8 mm Mylar
* Second degrader = 0.001 mm Mylar 
* Backwards E-field = -3.0 MV/m
* Forwards E-field = 24 kV/m


From the plots below it looks as though the muons were not slowed enough for the frictional cooling section of the cell to work, as the average energy remains constant at 0.2 MeV after the degrader. The number of muons plot suggests that very few are lost to the second mylar degrader, with it remaining at just below 9000. 
 
<img width="370" height="265" alt="image" src="https://github.com/user-attachments/assets/737934e9-86d1-464d-8deb-577d9e290a19" />

<img width="370" height="265" alt="image" src="https://github.com/user-attachments/assets/3237dcf1-97a3-4d75-acf7-7f5d506b92c6" />

However, from the energy versus time gif shown below it looks as though the average may have been skewed higher due to the high energy muons that do not lose much energy due to the electric field or degraders and so when they go through the accelerating field in the second half of the cell they just exit in the first 100 ns. 

![energy_v_time_log](https://github.com/user-attachments/assets/e203981c-833a-493e-830c-149eb91b2cda)

Chose to see how the energy distributions looked for the end of the cell, and after the second degrader and middle of the frictional cooling cell. From the distributions below can see that there are some muons that are reaching the correct energy regime. 

### Z = 520 mm (after the second degrader)

After the second degrader the distribution below shows that there are muons with very low energy as there is a spike below 0.1 MeV, this suggests these are the muons that are seen in the energy versus time gif that are below 1 keV. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/4d504f66-5d12-4cc8-82e5-eb40b1c8d950" />


### Z = 750 mm (middle of frictional cooling cell)

Compared to the distribution right after the second degrader the distribution seems to be the same this may be because the muons low enough in energy have reached equilibrium and so move through the cell unchanged, and those that are not able to be frictionally cooled are not affected by the low field. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/68e28e54-29af-4b76-bb9d-82d2901dc8b9" />

### Z = 1010 mm (end of cell)

This is seen again below, as the distribution looks very similar, and the amplitude of the low energy spike seems to be constant.

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/c0fac1b6-b37c-4623-8b74-26fa38f16fa2" />

To see how the low energy spike seen in the distribution was distribution plotted them separately, extracting only the muons with less than 1 keV and less than 50 keV. From the plots can see that most of the muons in this spike are most like below 1 keV, as there are very few muons seen in other bins when looking at every less than or equal to 50 keV. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/d65a66ba-7619-43e7-8a63-b5e148a221ff" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/7de94655-c6a3-4ff1-b199-71db9b78f9be" />


## With five microns of mylar in the middle 

To see if can get more low energy muons increased the second degrader to five microns. 

* Pressure = 5 mbar 
* Temperature = 290 K
* Input energy = 4 MeV monochromatic 
* First degrader = 0.8 mm Mylar
* Second degrader = 0.005 mm Mylar 
* Backwards E-field = -3.0 MV/m
* Forwards E-field = 24 kV/m

<img width="370" height="262" alt="image" src="https://github.com/user-attachments/assets/53aedb33-148a-4a4c-a465-30416209f371" />

<img width="370" height="262" alt="image" src="https://github.com/user-attachments/assets/5c39f619-34a6-4088-ade3-8e87dc9f775b" />


![energy_v_time_log](https://github.com/user-attachments/assets/e2055ae2-9dd6-4faa-a363-7c036cc2520a)


### Z = 520 mm (after the second degrader)

From the distribution below it looks as though there are more low energy muons as the spike below 0.1 MeV is much bigger compared to when only one micron was being used. With the spike being close to 2800 with five microns but close to 600 with one micron. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/e5e29246-3e17-4799-ba9f-356d81361d48" />


### Z = 750 mm (middle of frictional cooling cell)

Once again the distribution seems to have remained constant through the cell. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/14c907c5-0957-428d-9b81-d0925a0cbd56" />


### Z = 1010 mm (end of cell)

Looking at the extracted values shown below can see by the end of the frictional cooling cell there is a distribution of muons between 0.3 keV and 1 keV compared to one micron the distribution seems to more symmetrical and at greater amplitudes, suggesting there are more muons in this system that reach the equilibrium energy. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/562600f0-748f-4bfd-ba01-4d4a7f436812" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/153f04be-ea56-4c25-912e-2335c34af334" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/5c7600b4-9000-4ae5-b871-9876ba5813de" />

## With three microns 

To check between one micron and five microns sampled three microns to see how the distributions compared 

* Pressure = 5 mbar 
* Temperature = 290 K
* Input energy = 4 MeV monochromatic 
* First degrader = 0.8 mm Mylar
* Second degrader = 0.003 mm Mylar 
* Backwards E-field = -3.0 MV/m
* Forwards E-field = 24 kV/m

<img width="375" height="267" alt="image" src="https://github.com/user-attachments/assets/91c8c300-0619-4761-9c00-0e8f65d32f7d" />

<img width="375" height="267" alt="image" src="https://github.com/user-attachments/assets/4f15e1a1-4af3-4c83-aef7-b2c9ca5baffe" />

![energy_v_time_log](https://github.com/user-attachments/assets/79f8c0dd-c394-409e-91ea-d15aca7745a8)

As expected the distributions look the same but there are less muons reaching the equilibrium energy than five microns, but more muons than when one micron was used. This suggests from the three degraders sampled thicknesses closer to five microns have a greater yield of low energy muons. 

### Z = 520 mm (after the second degrader)

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/2f5de27e-1029-4a45-92eb-90f62fa85d3f" />

### Z = 750 mm (middle of frictional cooling cell)

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/925b0624-7da3-4f77-9ed3-7d7ecc116a6b" />


### Z = 1010 mm (end of cell)

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/ee818511-7a0b-4181-b78d-ab94b0c9d719" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/20abdaf1-373d-4f2a-83cb-73e0accc4423" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/d87ab1cd-6ec1-4413-98dd-15a697a24622" />


# Number of muons reaching equilibrium 

For the end of the cell sorted the zntuple for z = 1010 mm to extract the muons with energy less than 1 keV, less than 50 keV and greater than 50 keV using the commands shown in the snippet below. This allowed for the distributions of the low energy muons (less than 50 keV and less than 1 keV) to be plotted separately as they were lost in the whole energy distribution. 

```

# for below 1 keV
awk '((($4**2)+($5**2)+($6**2))/(2*105.66)) <= 0.001' Z1010.txt > less_1keV_1010.txt

# below 50 keV
awk '((($4**2)+($5**2)+($6**2))/(2*105.66)) <= 0.05' Z1010.txt > less_50keV_1010.txt

# above 50 keV
awk '((($4**2)+($5**2)+($6**2))/(2*105.66)) >= 0.05' Z1010.txt > above_50keV_1010.txt

```

Separating into files also meant that could count how many entries the files had, and so would give an indication of how many muons have this energy at the end of the cell. Though there may be duplicates in the file and so the number will not be exact. 

| Thickness of second degrader (microns) | Energy range | Number of entries in file |
| --------------------------------------- | ------------ | ------------------------- |
| 1.0 | E < 1 keV | 606 |
| 1.0 | E < 50 keV | 775 |
| 1.0 | E > 50 keV | 8160 |
| 3.0 | E < 1 keV | 1605 |
| 3.0 | E < 50 keV | 1796 |
| 3.0 | E > 50 keV | 7171 |
| 5.0 | E < 1 keV | 2611 |
| 5.0 | E < 50 keV | 2797 |
| 5.0 | E > 50 keV | 6156 |


# Adding width to the beam 

Wanted to see how adding some width to the momentum of the beam changed the results, first ran for one micron of mylar separating the two cells 

* Pressure = 5 mbar 
* Temperature = 290 K
* Input energy = 4 MeV with 2% momentum sigma 
* First degrader = 0.8 mm Mylar
* Second degrader = 0.001 mm Mylar 
* Backwards E-field = -3.0 MV/m
* Forwards E-field = 24 kV/m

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
tubs gas_cell outerRadius=$cell_radius length=$cell_length*0.5 material=He color=0,1,0
place gas_cell z=$cell_start+($cell_length*0.5)/2

# creating the gas cell and placing the cell
tubs gas_cell_two outerRadius=$cell_radius length=$cell_length*0.5 material=He color=0,0,1
place gas_cell_two z=$cell_start*1.2+($cell_length)*0.75

*******************************Degrader parameters**************************************
* degrader thickness in mm

# in mm
param -unset degrader_thickness=0.80

param -unset degrader2_thickness=0.001

# in K
param degrader_temp=298

# defining the degrader and placing the degrader
tubs degrader outerRadius=$cell_radius length=$degrader_thickness material=MYLAR color=1,0,0 
place degrader z=0.9*$cell_start

# defining the degrader and placing the degrader
tubs degrader_two outerRadius=$cell_radius length=$degrader2_thickness material=MYLAR color=1,0,0 
place degrader_two z=$cell_start*1.1+$cell_length*0.5

*****************************Fields****************************************************

************************Electric field*************************************************
# want to have an artifical spike in the electric field at position along the cell

fieldexpr E_backward length=$cell_length*0.5 radius=$cell_radius Ez=-$E_field_magnitude_back 


fieldexpr E_forward length=$cell_start+$cell_length*0.5 radius=$cell_radius Ez=$E_field_magnitude_for 

place E_forward z=$cell_start*1.2+($cell_length)*0.75
place E_backward z=$cell_start+($cell_length*0.5)/2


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

beam gaussian beamZ=-$cell_start sigmaX=0 sigmaY=0 meanMomentum=$P sigmaP=0.02*$P nEvents=10000 particle=mu+

************************Setting up the tuples*****************************************

fieldntuple field file=field z=-10,1010,10 format=ascii

**************************zntuple*****************************************************

zntuple zloop=$cell_start:($cell_start+$cell_length):10 format=asciiExtended

***********************beamlossntuple trace profile***********************************

beamlossntuple $He_density filename=beamloss require=(z>$cell_start&&z<$cell_start+$cell_length&&(Pz*Pz+Py*Py+Px*Px)<0.0000000001&&PDGid==-13&&(x*x+y*y<$cell_radius*$cell_radius)) format=asciiExtended

profile filename=profile.txt particle=mu+ zloop=-$cell_start:($cell_start+$cell_length):10 coordinates=centerline

*****************************timentuples***********************************************

do tim 0 2500
  timentuple time_output file=time_output time=$tim format=asciiExtended referenceParticle=1
enddo 

```



</details>



```

********************************Setting up the beam************************************

# mean momentum value chosen for Gaussian beam
param Ek=4 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-$cell_start sigmaX=0 sigmaY=0 meanMomentum=$P sigmaP=0.02*$P nEvents=10000 particle=mu+

```

The distribution after the first degrader, shown below, seems to have changed with more muons with energies less than 1.5 MeV, this will be because there now some muons with energy less than 4 MeV. Apart from this there seems to little change the distributions compared to because, but there is a slight decrease in the number of muons that reach equilibrium energy as shown in the table. 


| Thickness of second degrader (microns) | Energy range | Number of entries in file |
| --------------------------------------- | ------------ | ------------------------- |
| 1.0 | E < 1 keV | 579 |
| 1.0 | E < 50 keV | 727 |
| 1.0 | E > 50 keV | 6485 |


<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/775169b6-15d3-4c2d-840f-4a8c23fb0e7a" />


<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/3b21d918-2a72-4ba2-9d84-574756b3a102" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/36d8d671-03dd-4cf8-9fac-aa24d729e0ca" />

![energy_v_time_log](https://github.com/user-attachments/assets/4cc4aa60-dc08-46be-92b6-c8b44a6ab5f6)

### Z = 520 mm (after second degrader)

<img width="473" height="363" alt="z_520" src="https://github.com/user-attachments/assets/2a9fbdf8-0fb6-4338-9e90-6a0586447c10" />

### Z = 750 mm (middle of frictional cell)

<img width="473" height="363" alt="z_750" src="https://github.com/user-attachments/assets/9ffdad30-ad24-487f-a120-5a3b7d9f76e8" />


### Z = 1010 mm (end of cell)


<img width="473" height="363" alt="z_1010" src="https://github.com/user-attachments/assets/59728b94-636a-403c-9657-55c7b969cfaa" />

<img width="473" height="363" alt="z_1010_below_1kev" src="https://github.com/user-attachments/assets/d2abdf4a-db71-4ce3-b296-e9ef32e51a0d" />

<img width="473" height="363" alt="z_1010_below_50keV" src="https://github.com/user-attachments/assets/5d1e93de-5869-4e3a-b53b-7aeac6f18408" />

