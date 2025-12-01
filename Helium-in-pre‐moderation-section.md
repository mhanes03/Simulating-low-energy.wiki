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

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/3dd0e801-def7-4708-9ce9-93e10325ca18" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/15bc2d13-c459-4914-9f09-e1b49c2c2600" />

### Checking energy loss by calculating with stopping power 

* From the stopping power curve for muons in helium estimated the stopping power for 1.7 MeV muons to be $1.2 \ MeV cm^{2}/g$ 
* Calculated how much energy would be lost for 1000 mm shown in the table below 
* For 50 and 500 mbar the estimated final energies match well for the mean energy of the distributions 


| Pressure (mbar) | Length (mm) | Estimated energy loss (MeV) | Estimated final energy (MeV) |
| --------------------------------------- | ------------ | ------------------------- | ----- |
| 50 | 1000 | $9.96 \times 10^{-4}$ | 1.699 |
| 500 | 1000 |  $9.96 \times 10^{-3}$  | 1.690 |
| 1000 | 1000 |  0.0199  | 1.680 |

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


### 1500 mbar 

* 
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



## Higher pressures to see when will significantly impact energy loss 

* As expected energy loss is quicker and more muons stopped for higher pressures as will have a higher stopping power 
* Suggests with the 800 micron degrader above 50 bar is too high with temperature of 290 K

* 50 bar shows the best results for keeping muons for longer in the cell. Above 50 mm the number of muons drops considerably and quickly, this corresponds to the percent of energy dropping quickly. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/ff95040e-6bd9-4a87-b79d-b781d077c88b" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/ea6a218a-1195-49ec-aff1-8c5bcf62d9f5" />


## P = 50 bar 

* Plot for percent of energy left behind was using the average energy and so to see how the energy distribution changed in the cell produced the plots shown below.
* Chose to look at 25, 50 and 75 mm because 50 mm is where the behaviour changes quickly and compared it to 10 mm. 
* Amplitude for 75 mm is much lower than the other distributions, suggests there are very few muons, and so is too long to keep the muons in the helium.
* 25 mm and 50 mm look better and the distribution for 25 mm is close to a mean of 1.5 MeV which is good for before the 100 micron degrader. 50 mm could be used too but with a thinner degrader and muons may be less than 50 keV after the degrader and so captured by the frictional cooling. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/af98637f-3005-4b31-9b45-245306dadaad" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/f1454df3-e93d-4a06-8a0b-f186b55d48d8" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/57076bd6-0648-4c55-a27c-83e7910d804f" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/8a2f152c-447d-46a5-90fd-4f04fa405339" />

![energy_dist](https://github.com/user-attachments/assets/798cb332-f5bd-448a-9768-27809e905f42)


