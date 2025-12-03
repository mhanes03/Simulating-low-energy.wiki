## Helium in pre-moderation 

* Looked at losing energy using different densities of helium instead of a strong electric field 
* Kept the 800 micron degrader to see how the muons with mean energy ~ 1.7 MeV behave
* Sampled for T = 290 K at different pressures : 50, 500 mbar and 1 bar to see how many muons survived and how much energy was lost 
* Densities : $8.30 \times 10^{-6}$, $8.30 \times 10^{-5}$ and $1.66 \times 10^{-4} \ g/cm^{3}$


<details>


<summary>sample_helium_press.sh</summary>


```bash


press="50 500 1000"

for pressure in $press
do 

   mkdir $pressure

   cp input.g4bl ./$pressure
   
   cd $pressure

    # prints which thickness the simulation is being run with 
   echo "Running simulation start time = "$pressure "mbar"

   # runs simulation in the correct thickness directory
   apptainer run --app g4blmpi ~/g4blmpi_muoncooling_20250821.sif 16 input.g4bl Pressure=$pressure/1013 > g4_out

   mkdir zntuples
   mv Z* ./zntuples

   # move to previous directory   
   cd ..

done 

```


</details>


<img width="1222" height="361" alt="image" src="https://github.com/user-attachments/assets/d7a05699-6339-4cd4-aae5-77ab40c55587" />


* From graph below the energy loss for the different densities is very linear 
* The gap between each of the pressures seems constant 
* Each density kept nearly all the muons, the worst efficiency being ~ 90 % for 1 bar 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/d1a1280e-9074-4df3-bc57-9ff3f5dd79e0" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/66078b3b-0b89-476c-be53-c61d8f6c68ce" />


### Checking energy loss by calculating with stopping power 

* From the stopping power curve for muons in helium estimated the stopping power for 1.7 MeV muons to be $11 \ MeV cm^{2}/g$ 
* Calculated how much energy would be lost for 1000 mm shown in the table below 
* For 50 and 500 mbar the estimated final energies match well for the mean energy of the distributions 


| Pressure (mbar) | Length (mm) | Estimated energy loss (MeV) | Estimated final energy (MeV) |
| --------------------------------------- | ------------ | ------------------------- | ----- |
| 50 | 1000 | $9.13 \times 10^{-3}$ | 1.691 |
| 500 | 1000 |  0.091  | 1.609 |
| 1000 | 1000 |  0.183  | 1.517 |

<img width="646" height="497" alt="image" src="https://github.com/user-attachments/assets/b02cd23b-c1f0-4654-8049-68c7acd8b5a6" />

### 50 mbar 

* Didn't change the mean energy, distribution looks unchanged by the helium 
* Density is too low for this distribution of energies to have an appreciable impact 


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

# mbar to atm 
param -unset Pressure=5/1013 
param He_density=($Pressure*$MHe)/($R*$He_temp)

*****************************Fields*************************************************

# magnetic fields
param sol_inner_R=$cell_radius+0.1 
param sol_outer_R=$sol_inner_R+2

****************************Placing the gas cell*************************************

# define He-4 gas at some density and temperature
material He Z=2 A=$MHe state=g density=$He_density temperature=$He_temp pressure=$Pressure

# creating the gas cell and placing the cell
tubs gas_cell outerRadius=$cell_radius length=$cell_length material=He color=0,1,0
place gas_cell z=$cell_start+(($cell_length)*0.5)

*******************************Degrader parameters**************************************
* degrader thickness in mm

# in mm
param -unset degrader_thickness=0.80


# defining the degrader and placing the degrader
tubs degrader outerRadius=$cell_radius length=$degrader_thickness material=MYLAR color=1,0,0 
place degrader z=0.9*$cell_start


*****************************Fields****************************************************

************************Electric field*************************************************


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

beam gaussian beamZ=-$cell_start sigmaX=5 sigmaY=5 meanMomentum=$P sigmaP=0.02*$P nEvents=1e6 particle=mu+

************************Setting up the tuples*****************************************

fieldntuple field file=field z=-10,1010,10 format=ascii

**************************zntuple*****************************************************

zntuple zloop=-$cell_start:($cell_start+$cell_length):5 format=asciiExtended

***********************beamlossntuple trace profile***********************************

beamlossntuple $He_density filename=beamloss require=(z>$cell_start&&z<$cell_start+$cell_length&&(Pz*Pz+Py*Py+Px*Px)<0.0001&&PDGid==-13&&(x*x+y*y<$cell_radius*$cell_radius)) format=asciiExtended

profile filename=profile.txt particle=mu+ zloop=-$cell_start:($cell_start+$cell_length):10 coordinates=centerline

*****************************timentuples***********************************************

do tim 0 500
  timentuple time_output file=time_output time=$tim format=asciiExtended referenceParticle=1
enddo 

```


</details>


<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/e88858c9-2da0-417f-810b-3df2aeaac504" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/1e9b58fa-389a-4444-86ec-f3736062b0b4" />


### 500 mbar 

* Looks like the mean energy changed to ~ 1.5 MeV after 1000 mm 
* Suggests that a bar may be enough after 500 mm to lower the mean to 1.5 MeV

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

# mbar to atm 
param -unset Pressure=5/1013 
param He_density=($Pressure*$MHe)/($R*$He_temp)

*****************************Fields*************************************************

# magnetic fields
param sol_inner_R=$cell_radius+0.1 
param sol_outer_R=$sol_inner_R+2

****************************Placing the gas cell*************************************

# define He-4 gas at some density and temperature
material He Z=2 A=$MHe state=g density=$He_density temperature=$He_temp pressure=$Pressure

# creating the gas cell and placing the cell
tubs gas_cell outerRadius=$cell_radius length=$cell_length material=He color=0,1,0
place gas_cell z=$cell_start+(($cell_length)*0.5)

*******************************Degrader parameters**************************************
* degrader thickness in mm

# in mm
param -unset degrader_thickness=0.80


# defining the degrader and placing the degrader
tubs degrader outerRadius=$cell_radius length=$degrader_thickness material=MYLAR color=1,0,0 
place degrader z=0.9*$cell_start


*****************************Fields****************************************************

************************Electric field*************************************************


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

beam gaussian beamZ=-$cell_start sigmaX=5 sigmaY=5 meanMomentum=$P sigmaP=0.02*$P nEvents=1e6 particle=mu+

************************Setting up the tuples*****************************************

fieldntuple field file=field z=-10,1010,10 format=ascii

**************************zntuple*****************************************************

zntuple zloop=-$cell_start:($cell_start+$cell_length):5 format=asciiExtended

***********************beamlossntuple trace profile***********************************

beamlossntuple $He_density filename=beamloss require=(z>$cell_start&&z<$cell_start+$cell_length&&(Pz*Pz+Py*Py+Px*Px)<0.0001&&PDGid==-13&&(x*x+y*y<$cell_radius*$cell_radius)) format=asciiExtended

profile filename=profile.txt particle=mu+ zloop=-$cell_start:($cell_start+$cell_length):10 coordinates=centerline

*****************************timentuples***********************************************

do tim 0 500
  timentuple time_output file=time_output time=$tim format=asciiExtended referenceParticle=1
enddo 

```


</details>


<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/9777248c-10b4-4a11-8ac4-439db7c4ef01" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/d4e6f42b-c8e6-4021-9bf1-2125b57a9e84" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/4f988448-6439-403b-b232-f84d3882f307" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/9618f5c7-60f1-4e99-bea4-84fa9e08133b" />

### 1000 mbar 

* Lowers to mean 1.5 MeV after 500 mm suggests that 1.5 bar may do it in 250 mm 
* Distribution starts to shift more to the left by 1000 mm which is desirable 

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

# mbar to atm 
param -unset Pressure=5/1013 
param He_density=($Pressure*$MHe)/($R*$He_temp)

*****************************Fields*************************************************

# magnetic fields
param sol_inner_R=$cell_radius+0.1 
param sol_outer_R=$sol_inner_R+2

****************************Placing the gas cell*************************************

# define He-4 gas at some density and temperature
material He Z=2 A=$MHe state=g density=$He_density temperature=$He_temp pressure=$Pressure

# creating the gas cell and placing the cell
tubs gas_cell outerRadius=$cell_radius length=$cell_length material=He color=0,1,0
place gas_cell z=$cell_start+(($cell_length)*0.5)

*******************************Degrader parameters**************************************
* degrader thickness in mm

# in mm
param -unset degrader_thickness=0.80


# defining the degrader and placing the degrader
tubs degrader outerRadius=$cell_radius length=$degrader_thickness material=MYLAR color=1,0,0 
place degrader z=0.9*$cell_start


*****************************Fields****************************************************

************************Electric field*************************************************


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

beam gaussian beamZ=-$cell_start sigmaX=5 sigmaY=5 meanMomentum=$P sigmaP=0.02*$P nEvents=1e6 particle=mu+

************************Setting up the tuples*****************************************

fieldntuple field file=field z=-10,1010,10 format=ascii

**************************zntuple*****************************************************

zntuple zloop=-$cell_start:($cell_start+$cell_length):5 format=asciiExtended

***********************beamlossntuple trace profile***********************************

beamlossntuple $He_density filename=beamloss require=(z>$cell_start&&z<$cell_start+$cell_length&&(Pz*Pz+Py*Py+Px*Px)<0.0001&&PDGid==-13&&(x*x+y*y<$cell_radius*$cell_radius)) format=asciiExtended

profile filename=profile.txt particle=mu+ zloop=-$cell_start:($cell_start+$cell_length):10 coordinates=centerline

*****************************timentuples***********************************************

do tim 0 500
  timentuple time_output file=time_output time=$tim format=asciiExtended referenceParticle=1
enddo 

```


</details>


<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/f4da0f9b-5b06-4914-b43e-4060dd79fe09" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/6941f614-af9b-455a-bc43-c717f11fd529" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/5951470d-f800-42e7-81da-7f37376804d9" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/34a7e59f-2dae-40aa-a258-b104574da6cf" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/0e8dfc8f-a508-4a28-aa8f-37be1ee67dba" />

## Higher pressures 

Saw from 1 bar that may need higher pressures to lower the average energy in smaller z, so estimated the energy loss for up to 2 bar of helium. The estimated energy loss and average final energy is shown below. 

| Pressure (mbar) | Length (mm) | Estimated energy loss (MeV) | Estimated final energy (MeV) |
| --------------------------------------- | ------------ | ------------------------- | ----- |
| 50 | 1000 | $9.13 \times 10^{-3}$ | 1.691 |
| 500 | 1000 | 0.091  | 1.609 |
| 1000 | 1000 |  0.183  | 1.517 |
| 1500 | 1000 |  0.274  | 1.426 |
| 2000 | 1000 |  0.365  | 1.335 |

### 1500 mbar 

* The mean was lowered to ~ 1.5 MeV after 250 mm 
* Then the mean was lowered to ~ 1.25 MeV after 500 mm 
* By 750 mm the distribution began to lean left shifting more by 1000 mm 
* Mean energy lowers to ~ 1 MeV after 1000 mm, this is more than expected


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

# mbar to atm 
param -unset Pressure=5/1013 
param He_density=($Pressure*$MHe)/($R*$He_temp)

*****************************Fields*************************************************

# magnetic fields
param sol_inner_R=$cell_radius+0.1 
param sol_outer_R=$sol_inner_R+2

****************************Placing the gas cell*************************************

# define He-4 gas at some density and temperature
material He Z=2 A=$MHe state=g density=$He_density temperature=$He_temp pressure=$Pressure

# creating the gas cell and placing the cell
tubs gas_cell outerRadius=$cell_radius length=$cell_length material=He color=0,1,0
place gas_cell z=$cell_start+(($cell_length)*0.5)

*******************************Degrader parameters**************************************
* degrader thickness in mm

# in mm
param -unset degrader_thickness=0.80


# defining the degrader and placing the degrader
tubs degrader outerRadius=$cell_radius length=$degrader_thickness material=MYLAR color=1,0,0 
place degrader z=0.9*$cell_start


*****************************Fields****************************************************

************************Electric field*************************************************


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

beam gaussian beamZ=-$cell_start sigmaX=5 sigmaY=5 meanMomentum=$P sigmaP=0.02*$P nEvents=1e6 particle=mu+

************************Setting up the tuples*****************************************

fieldntuple field file=field z=-10,1010,10 format=ascii

**************************zntuple*****************************************************

zntuple zloop=-$cell_start:($cell_start+$cell_length):5 format=asciiExtended

***********************beamlossntuple trace profile***********************************

beamlossntuple $He_density filename=beamloss require=(z>$cell_start&&z<$cell_start+$cell_length&&(Pz*Pz+Py*Py+Px*Px)<0.0001&&PDGid==-13&&(x*x+y*y<$cell_radius*$cell_radius)) format=asciiExtended

profile filename=profile.txt particle=mu+ zloop=-$cell_start:($cell_start+$cell_length):10 coordinates=centerline

*****************************timentuples***********************************************

do tim 0 500
  timentuple time_output file=time_output time=$tim format=asciiExtended referenceParticle=1
enddo 

```


</details>

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/ff5ce65e-2b1c-4c00-8ef7-fb7ffdd636f5" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/cc1c99af-0caf-4381-b9c2-d434029b759d" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/d75cb9f9-9179-44e7-84f9-05e932bc3dc2" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/a272a18c-e3df-48a1-bf35-9170a72dc163" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/6fa910e1-656b-47e3-b749-c62827575555" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/f7a745d6-b708-4afb-a94a-fd9f3b212709" />

## 2 bar 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/e1baaeca-7a3c-41c6-a88b-1f3a7ee0d3db" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/6c63574a-b428-4296-8d63-842d23a20301" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/b5322321-6b0a-4621-8b5d-46e212974857" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/8a190c9a-9057-4bb4-8056-ee59c89e913b" />


## Lower temperature

<img width="1245" height="369" alt="image" src="https://github.com/user-attachments/assets/402adc19-b2ac-4b92-85d7-4fea35906b38" />

* Ran the same simulations but for 10 K instead of 290 K 
* Ran for 50, 500 and 1000 mbar 
* Corresponds to densities $2.41 \times 10^{-4}$, $2.41 \times 10^{-3}$ and $4.82 \times 10^{-3} \ g/cm^{3}$

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/f819211e-cb5b-43b1-aae5-60ae5764de0c" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/5ee06d78-af96-432b-88db-fb3e0775e7d6" />


| Pressure (mbar) | Length (mm) | Estimated energy loss (MeV) | Estimated final energy (MeV) |
| --------------------------------------- | ------------ | ------------------------- | ----- |
| 50 | 1000 | 0.265 | 1.435 |
| 500 | 1000 |  2.648  | 0 |
| 1000 | 1000 |  5.269  | 0 |

## 50 mbar 

* Lowers to ~ 1.5 MeV mean by 250 mm 
* 1 MeV mean by 1000 mm 
* Distribution begins to lean left after 750 mm 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/07169653-2618-4af2-88da-9625049e30e7" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/0a743d73-6cfa-4427-a9b0-1a1855286223" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/bf98cc6b-e095-4e9e-a3ed-097358b47e93" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/98b1d39d-119c-4588-81b0-18e556967458" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/92d11de3-a34a-4143-ba17-9618db1b17ec" />


## 500 mbar 

* Very few muons make it to 420 mm which is highest z position that has muons 
* Number of muons drops significantly after 200 mm where ~ 60 % make it
* From the estimated energy loss it follows that the muons did not survive 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/f3e695e1-7d44-4bfb-b269-4452bd5a1bae" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/2f63a837-0306-4303-8bd5-bbde108b3b04" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/d3312d39-e213-4c97-8530-95b71fd8a0d7" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/4903a06c-7d66-43de-aee8-95099b307e05" />


* If use low temperature should stay between 50 and 500 mbar to retain more muons 

