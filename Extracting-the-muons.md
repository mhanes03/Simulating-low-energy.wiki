# Extracting the muons

To extract the muons will first trying to apply an electric field that will help them reach 15 keV and then try to extract them from the cell, using the energy versus z gif as a function of time as shown below decided to first add a timed electric field after 40 ns that should accelerate the muons further. 

## Run one 

For the muons to reach approximately 15 keV over 100 mm of the cell calculated that the electric field after 40 ns should be 0.15 MV/m, for the first run just added an extra field to add to the frictional field after 40 ns. But because the frictional electric field of 24 kV/m was still there with the helium it meant that it fell in energy again because it was still less than 50 keV so could be frictionally cooled. 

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

param -unset extraction_e_field=0.126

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

# creating the gas cell and placing the cell
tubs gas_cell_two outerRadius=$cell_radius length=$cell_length*0.1 material=He color=0,0,1
#place gas_cell_two z=365


*******************************Degrader parameters**************************************
* degrader thickness in mm

# in mm
param -unset degrader_thickness=0.80

param -unset degrader2_thickness=0.05

param -unset degrader3_thickness=0.12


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

fieldexpr E_extract length=$cell_length*0.1 radius=$cell_radius Ez=$extraction_e_field tmin=40

place E_extract z=270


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

zntuple zloop=$cell_start:($cell_start+$cell_length):10 format=asciiExtended

***********************beamlossntuple trace profile***********************************

beamlossntuple $He_density filename=beamloss require=(z>$cell_start&&z<$cell_start+$cell_length&&(Pz*Pz+Py*Py+Px*Px)<0.0001&&PDGid==-13&&(x*x+y*y<$cell_radius*$cell_radius)) format=asciiExtended

profile filename=profile.txt particle=mu+ zloop=-$cell_start:($cell_start+$cell_length):10 coordinates=centerline

*****************************timentuples***********************************************

do tim 0 2500
  timentuple time_output file=time_output time=$tim format=asciiExtended referenceParticle=1
enddo 

```


</details>

![energy_v_time_log](https://github.com/user-attachments/assets/18c67de9-7930-407e-8fe4-98eaf86f40f5)
![energy_v_z_log](https://github.com/user-attachments/assets/a10e2337-64c5-43ad-8e07-2ce46bd96868)




## Run two 

To see if removing the frictional electric field helped shortened it so it ended at 300 mm, left the helium after to see if it lowered the energy of the muons after being accelerated by a larger field. 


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

param -unset extraction_e_field=0.126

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

# creating the gas cell and placing the cell
tubs gas_cell_two outerRadius=$cell_radius length=$cell_length*0.1 material=He color=0,0,1
#place gas_cell_two z=365


*******************************Degrader parameters**************************************
* degrader thickness in mm

# in mm
param -unset degrader_thickness=0.80

param -unset degrader2_thickness=0.05

param -unset degrader3_thickness=0.12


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

fieldexpr E_forward length=$cell_start+$cell_length*0.1 radius=$cell_radius Ez=$E_field_magnitude_for 

fieldexpr E_forward_1 length=$cell_start radius=$cell_radius Ez=$E_field_magnitude_for 

place E_forward_1 z=210
place E_forward z=264
place E_forward_1 z=110

place E_backward z=$cell_start+($cell_length*0.1)/2
place E_backward2 z=162
#place E_backward3 z=264

fieldexpr E_extract length=$cell_length*0.1 radius=$cell_radius Ez=$extraction_e_field tmin=40

place E_extract z=270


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

zntuple zloop=$cell_start:($cell_start+$cell_length):10 format=asciiExtended

***********************beamlossntuple trace profile***********************************

beamlossntuple $He_density filename=beamloss require=(z>$cell_start&&z<$cell_start+$cell_length&&(Pz*Pz+Py*Py+Px*Px)<0.0001&&PDGid==-13&&(x*x+y*y<$cell_radius*$cell_radius)) format=asciiExtended

profile filename=profile.txt particle=mu+ zloop=-$cell_start:($cell_start+$cell_length):10 coordinates=centerline

*****************************timentuples***********************************************

do tim 0 2500
  timentuple time_output file=time_output time=$tim format=asciiExtended referenceParticle=1
enddo 

```


</details>

![energy_v_z_log](https://github.com/user-attachments/assets/93e4ac0d-6f4c-4dca-8ce3-56de98ef3b2e)
![energy_v_time_log](https://github.com/user-attachments/assets/17cc5e12-2fb7-486b-b81e-003f94ab2bab)



## Run three 

Removed the helium so they just went into vacuum after 300 mm to see if they would remain at constant energy after leaving the electric field and helium. 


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

param -unset extraction_e_field=0.126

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
tubs gas_cell_two outerRadius=$cell_radius length=$cell_length*0.1 material=He color=0,0,1
place gas_cell_two z=364

# creating the gas cell and placing the cell
tubs gas_cell_two outerRadius=$cell_radius length=$cell_length*0.1 material=He color=0,0,1
#place gas_cell_two z=365


*******************************Degrader parameters**************************************
* degrader thickness in mm

# in mm
param -unset degrader_thickness=0.80

param -unset degrader2_thickness=0.05

param -unset degrader3_thickness=0.12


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

fieldexpr E_forward length=$cell_start+$cell_length*0.1 radius=$cell_radius Ez=$E_field_magnitude_for 

fieldexpr E_forward_1 length=$cell_start radius=$cell_radius Ez=$E_field_magnitude_for 

place E_forward_1 z=210
place E_forward z=264
place E_forward_1 z=110

place E_backward z=$cell_start+($cell_length*0.1)/2
place E_backward2 z=162
#place E_backward3 z=264

fieldexpr E_extract length=$cell_length*0.1 radius=$cell_radius Ez=$extraction_e_field tmin=40

place E_extract z=270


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

zntuple zloop=$cell_start:($cell_start+$cell_length):10 format=asciiExtended

***********************beamlossntuple trace profile***********************************

beamlossntuple $He_density filename=beamloss require=(z>$cell_start&&z<$cell_start+$cell_length&&(Pz*Pz+Py*Py+Px*Px)<0.0001&&PDGid==-13&&(x*x+y*y<$cell_radius*$cell_radius)) format=asciiExtended

profile filename=profile.txt particle=mu+ zloop=-$cell_start:($cell_start+$cell_length):10 coordinates=centerline

*****************************timentuples***********************************************

do tim 0 2500
  timentuple time_output file=time_output time=$tim format=asciiExtended referenceParticle=1
enddo 


```



</details>


![energy_v_z_log_upto_200](https://github.com/user-attachments/assets/e920a56c-035b-466c-afa2-dd7bbccd7145)
![energy_v_time_log](https://github.com/user-attachments/assets/d1597fce-566a-4ba1-a9b5-998d246434ef)



## Run four 

Realised that the electric field is not actually timed but is just on from the start and so have tried to define the electric field as below. But with the field set to 0.126 MV/m it is producing a field of 5.064 MV/m. 

```
fieldexpr E_extract length=$cell_length*0.1 radius=$cell_radius Ez=$extraction_e_field time=t tmin=40 tmax=1e9 timeOffset=2000

place E_extract z=270
```
![energy_v_z_log_upto_200](https://github.com/user-attachments/assets/3c9ddd58-28a8-45fc-ae29-086e7fc1916f)
![energy_v_time_log](https://github.com/user-attachments/assets/847799a7-f6d8-4ddf-9da4-2b2b42ea2559)



## Run five

The electric field using above with the extraction field set at 0.126 MV/m was 5.064 and so scaled the electric field down by 40 to see if this gave the correct magnitude. From the field file it is the correct value for the electric field it is just turning on before 40 ns. 

```
param -unset extraction_e_field=3.15e-3

fieldexpr E_extract length=$cell_length*0.1 radius=$cell_radius Ez=$extraction_e_field time=t tmin=40 tmax=1e9 timeOffset=2000

place E_extract z=270

```
![energy_v_time_log](https://github.com/user-attachments/assets/bf5c3bc8-2d10-4843-8197-3781188fe5a1)
![energy_v_z_log_upto_200](https://github.com/user-attachments/assets/358563b1-c633-4631-bd14-5ccac15a4618)


## Run six

Chose to look at the way that it was implemented in cooling.g4bl by Chris and ran the simulation with the field implemented as shown below. From the gifs it looks like the field is now turning on after 40 ns, because the gifs look like they did before the extraction field was added before 40 ns. The muons enter vacuum without any field applied after 320 mm and so seem to carry on at the energy they reach by the end of the extraction field which is between 4 keV and 900 eV. To get them to a transport energy of 15 keV, will try extending the field over the vacuum section, and will need to add a more realistic ramp up of 10 ns instead of 1 ns. 

```
param -unset extraction_e_field=0.126

fieldexpr E_extract length=$cell_length*0.1 radius=$cell_radius Ez=$extraction_e_field time=t tmin=0 tmax=1 timeOffset=40

place E_extract z=270
```
![energy_v_time_log](https://github.com/user-attachments/assets/97e09955-dec0-4b01-8d96-3a59998e34bd)
![energy_v_z_log_upto_200](https://github.com/user-attachments/assets/56c48e09-36a3-443b-a087-c5426e3dc85e)

## Run seven 

<img width="1068" height="240" alt="image" src="https://github.com/user-attachments/assets/bd0349d9-8d6a-446d-9d6f-30f3749f3ad5" />

Extended the electric field over the whole 300 mm, with only helium in the first 100 mm after the pre-moderation section, and then 200 mm of the field and vacuum as indicated by the diagram above. The extraction field is set to 150 kV/m with a 1 ns ramp up. From the energy versus time gif it is clear to see there is a separation between the higher energy muons that were close to 1 keV in the frictional cooling section and the ones that were a few 100 keV. The time spread seems to remain constant once the muons reach the vacuum part of the cell staying at approximately 300 ns. But looking at the energy versus z gif can see that the z spread increases with time, but can also see the separation between the low energy muons and the higher energy ones, suggesting that it is more difficult to extract muons below 200 eV. 

```
fieldexpr E_extract length=$cell_length*0.1 radius=$cell_radius Ez=$extraction_e_field time=t tmin=0 tmax=1 timeOffset=40

fieldexpr E_extract_2 length=$cell_length*0.2 radius=$cell_radius Ez=$extraction_e_field_full time=t tmin=0 tmax=1 timeOffset=40

```

![energy_v_time_log](https://github.com/user-attachments/assets/d6671da7-ed05-4fca-b4a6-9a0689a7a534)

![energy_v_z_log_upto_200](https://github.com/user-attachments/assets/5a065ea1-120a-4db2-a5c9-da45dde433a9)


## Run eight 




