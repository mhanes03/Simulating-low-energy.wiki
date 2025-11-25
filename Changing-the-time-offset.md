# Changing time offset of extraction field

### Before extraction field is switched on 

<img width="1000" height="419" alt="image" src="https://github.com/user-attachments/assets/462fa88c-3fdb-4e6d-b809-f5e11a41d88d" />

### After extraction field is switched on 

<img width="1000" height="437" alt="image" src="https://github.com/user-attachments/assets/ff680cc1-66b4-4026-8e9a-4e5c91274d43" />


Wanted to see how changing the time offset of when the field was turned on changed how the muons were extracted. Ran the simulations varying the timed field from 40 ns to 120 ns in steps of 20 ns then 200 ns as well to see how later times behaved. 

Used the bash script shown below 

<details>

<summary>change_time.sh</summary>


```bash

time="40 60 80 100 120 200"

for starts in $time
do 

   mkdir $starts

   cp input.g4bl ./$starts
   
   cd $starts

    # prints which thickness the simulation is being run with 
   echo "Running simulation start time = "$starts

   # runs simulation in the correct thickness directory
   apptainer run --app g4blmpi ~/g4blmpi_muoncooling_20250821.sif 16 input.g4bl start_time=$starts > g4_out

   mkdir zntuples
   mv Z* ./zntuples

   # move to previous directory   
   cd ..

done 

```


</details>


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
param -unset extraction_e_field_full=0.15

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
place gas_cell_two z=264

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

param -unset start_time=40

fieldexpr E_extract length=$cell_length*0.1 radius=$cell_radius Ez=$extraction_e_field time=t tmin=0 tmax=1 timeOffset=$start_time

fieldexpr E_extract_2 length=$cell_length*0.2 radius=$cell_radius Ez=$extraction_e_field_full time=t tmin=0 tmax=1 timeOffset=$start_time

place E_extract z=270

place E_extract_2 z=421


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


* Each of the times seem to have a bunch of muons that have energy less than 1 keV which don't seem to be affected by the extraction electric field. The bunch seems to get larger as the time delay is increased 
* It looks like the time spread is narrowing somewhat as the time delay is increased, may be because muons have longer to reach the equilibrium energy (~ 0.7 keV) and so when extraction field is applied they can move together
* But for 200 ns offset the time spread of the majority of muons increases, compared to earlier times, suggesting that this is too late to turn the field on 
* 80 - 120 ns show shorter and more consistent time spreads than other times for the majority of muons approaching the transport energy ~ 15 keV

## t = 40 ns 

The table below shows the time spread for each of the z position to see if the time spread will change depending on when the extraction electric field was turned on. The stills from the energy versus time gif for each corresponding position are shown below. 

* The time distribution for the same z positions were plotted together to help work out the time spread for each z position 
* From the energy versus time plots can see that the muons that are reaching ~ 15 keV are those that are after 100 ns, the time spread is estimated from points past 100 ns
* The muons before 100 ns are the higher energy prompt muons that are not captured by the frictional cooling and so are not extracted
* Time spread from both seems to be between 200 - 260 ns for t = 40 ns offset
* The majority of muons arriving after 100 ns arrive with a time spread of ~ 100 - 150 ns 

### Time spread 

| z (mm) | Time spread (ns) | Majority time spread (ns)|
| -------------- | ------------ | ---- |
| 320 | 200 | 150 |
| 420 | 260 | 100 |
| 520 | 250 | 100 |

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/e4f69cc3-83d8-4854-a495-852572e4cc15" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/d5a2687a-1784-4e5c-9cbe-1e3f19b09a99" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/2b657ecf-bd61-4417-a3aa-a199cc80178f" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/36cbc827-3d94-42c7-bc57-2be9c07f191d" />

![energy_v_time_log](https://github.com/user-attachments/assets/6b83cff0-82c3-4c40-81d0-1f78c82dd075)


### z spread 

* z spread increases as the time increases up to ~ 300 mm by t = 200 ns 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/4c842e17-d949-4b43-a2a7-0873850e9a89" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/da0ede6d-1e74-493e-ac6e-723a4ad9fa1b" />


![energy_v_z_log_upto_200](https://github.com/user-attachments/assets/1c03e74a-3d9c-479e-8673-f71a96f57a83)



## t = 60 ns 

* Estimated the time spread after 100 ns because majority of muons that were captured by frictional cooling and so are the ones being extracted are after this time. Before 100 ns it is the prompt high energy muons. 
* For t = 60 ns there are a few muons that are arriving after ~ 250 ns up to 500 ns but from distribution and energy versus time plot can see the majority are before this. So if they are excluded from the time spread estimates the estimates are between ~ 100 - 125 ns. 

### Time spread 

| z (mm) | Time spread (ns) | Majority time spread (ns) |
| -------------- | ------------ | ---- |
| 320 | 400 | 100 |
| 420 | 275 | 125 |
| 520 | 350 | 125 |

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/b85b157a-3d40-439d-9748-bed451852a21" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/227ad648-dfb7-4ffb-9eb6-6beb7cf8f5c8" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/8912018c-2435-4a86-ad4d-41ccd5a5a30a" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/e8ba4c35-8fd8-4ae8-a264-701368541ded" />

![energy_v_time_log](https://github.com/user-attachments/assets/b7b77f6a-7764-4aeb-9201-2312763f6be9)


### z spread 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/7b54d43c-140e-401b-bb7a-4576b42e9cf8" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/d61dda5d-3c8d-4c45-9cd5-8096b55b4af8" />


![energy_v_z_log_upto_200](https://github.com/user-attachments/assets/e94e3629-792e-475c-a308-d72ecdf59950)

## t = 80 ns 

* The majority of the muons that reach transport energy ~ 15 keV have a time spread ~ 100 ns
* If all the muons that are in the right energy are included in the time spread estimate it increases ~ 300 ns 
* The ones before are excluded because from energy versus time these are the higher energy prompt muons that cannot be captured 

### Time spread 

| z (mm) | Time spread (ns) | Majority time spread (ns)
| -------------- | ------------ | ---- |
| 320 | 300 | 100 |
| 420 | 300 | 100 |
| 520 | 300 | 75 | 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/f123cb74-a44a-4d94-b52c-51490cbbbd3f" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/b6e6bfaf-e552-4f81-b346-016d468ebf62" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/4de5cb51-1983-4ca1-a619-413e4f1895f7" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/07437e30-f0c7-4a45-a1bd-e7092cecc0ae" />

![energy_v_time_log](https://github.com/user-attachments/assets/32476cf3-532e-439c-a060-75f38a082702)

### z spread 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/e6d83368-02a3-414d-a7de-09de8058a3b5" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/6665c248-6528-4a7f-a417-9a31eb4c5107" />


![energy_v_z_log_upto_200](https://github.com/user-attachments/assets/fcc76a70-142d-4e95-8afa-ca3acf31e61e)



## t = 100 ns

* The swarm of muons reaching the transport energy ~ 15 keV had a time spread of 100 ns 
* If all the muons in this energy range are included the time spread increases to 250 ns 


### Time spread


| z (mm) | Time spread (ns) | Majority time spread (ns) |
| -------------- | ------------ | ---- |
| 320 | 250 | 100 |  
| 420 | 250 | 100 | 
| 520 | 250 | 100 |

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/8d6d450c-e17e-4685-8d2d-351394be05d9" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/3d3368de-97e4-4e5f-8f9d-9633286d71e1" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/a72a3b3e-a675-4c0a-a57e-fc9ee3dda79d" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/fd7910e0-020a-4d0a-9255-f8fb30e55d6e" />

![energy_v_time_log](https://github.com/user-attachments/assets/cdba3eca-6236-4c1b-8464-8d4f44f4b1cc)

### z spread 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/53163de9-74eb-4e88-b9fe-a0a3fa09f796" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/1d772c80-bfc6-4b87-9b7a-b378dd5236e7" />


![energy_v_z_log_upto_200](https://github.com/user-attachments/assets/c3ffa66e-69c8-4215-a0be-159513130b43)




## t = 120 ns 

* The majority of muons approaching the transport energy ~ 15 keV had a time spread of ~ 100 ns 
* When including all muons approaching the transport energy the time spread was ~ 225 - 300 ns 


### Time spread 

| z (mm) | Time spread (ns) | Majority time spread |
| -------------- | ------------ | ---- |
| 320 | 300 | 100 |
| 420 | 225 | 100 |
| 520 | 225 | 100 |

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/3b569aec-7552-4d83-a64b-ba034c49f74b" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/8b8eedfe-e6ff-428a-a939-034e4974436d" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/536f9852-859e-428f-a3a1-c7406742cd32" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/d8cc181f-41bd-4fff-be22-62165b077658" />

![energy_v_time_log](https://github.com/user-attachments/assets/5be04ccb-0086-48f6-a386-8bdeb0bfe4d7)

### z spread 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/3bf4cd9f-4210-44f2-8cb4-3a08f1ad8942" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/e0ea3a76-fa0e-4f86-97dc-6fbe3a570005" />


![energy_v_z_log_upto_200](https://github.com/user-attachments/assets/ebb2599a-0920-4ff7-889c-667d64e44bc7)



## t = 200 ns 

* Time spread of the majority of the muons that were approaching the transport energy ~ 15 keV was ~ 150 - 175 ns
* When considering all the muons that approached this energy though the time spread increased to ~ 300 ns 
* The time spread for the majority of the muons was larger for this offset than earlier times, suggesting this is too late to turn the extraction field on for these parameters 

### Time spread 

| z (mm) | Time spread (ns) | Majority time spread (ns) |
| -------------- | ------------ | --- |
| 320 | 275 | 175 | 
| 420 | 225 | 175 | 
| 520 | 300 | 150 | 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/8f1f8513-ac1a-4aef-b7f9-c3420bf79b69" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/c53114b1-74d4-4fce-b864-205599cbe710" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/ab663cc3-6549-422f-be55-571aa4f5bcc8" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/8c34c8c0-1eed-403c-bfff-aeb9404219c6" />

![energy_v_time_log](https://github.com/user-attachments/assets/079be062-3f7e-456c-9e28-9cd003e08596)

### z spread 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/da6210d7-b093-468b-94b4-19d5a1dcb0f1" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/785035e2-3d96-4b6f-aed2-f4f05f291fd0" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/ecac4bb4-ee71-4d2f-a4c9-64cc1cee6ea8" />



![energy_v_z_log_upto_180_300](https://github.com/user-attachments/assets/3007eca4-a8ba-4046-a818-8d4a61da23ea)


![energy_v_z_log_upto_200](https://github.com/user-attachments/assets/9d0e9c0e-47f2-467b-a9c5-f9bb9215972f)


## Splitting of high and low energies

To find out why this is happening chose to look at 200 ns time offset because this had the largest gap and so thought it may be more obvious than the other time offsets. 

* Decided to look at the x versus y because it looked as though the muons weren't gaining energy from the field as they should so suggested they were not in the field 
* Can see from x versus y that the muons are still in the cell up to 520 mm, but there looks to be a scattering of the muons after 320 mm when they enter the vacuum 
* Looked at Px versus Py to see if they were gaining energy transversely but the momentum values seem to remain quite constant after 320 mm 

### x versus y as a function of z

![x_y_one](https://github.com/user-attachments/assets/b38f2d49-7cd4-4795-babf-5a61c3c79e62)

### Px versus Py as a function of z

![px_py_two](https://github.com/user-attachments/assets/135c5113-7204-48e2-84c8-999cae999849)



