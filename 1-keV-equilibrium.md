# 1 keV equilibrium 

Chose to try and reach the equilibrium energy values identified in the plot shown below from [1]. For runs one and two tried to reach the stable equilibrium at 1 keV and then for run three changed the input energy to be 50 keV as this was closer to the unstable equilibrium at 42 keV. 

<img width="646" height="497" alt="image" src="https://github.com/user-attachments/assets/b02cd23b-c1f0-4654-8049-68c7acd8b5a6" />


## Run one 

In this run the equilibrium value of approximately 1 keV was reached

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
param -unset E_field_magnitude=0.0456

param -unset factor=0.0
param -unset position=$cell_start+($cell_length*$factor)
param -unset field_len=$cell_length-($position-$cell_start)

****************************Placing the gas cell*************************************

# define He-4 gas at some density and temperature
material He Z=2 A=$MHe state=g density=$He_density temperature=$He_temp pressure=$Pressure

# creating the gas cell and placing the cell
tubs gas_cell outerRadius=$cell_radius length=$cell_length material=He color=0,1,0
place gas_cell z=$cell_start+($cell_length/2) 

*****************************Fields****************************************************

************************Electric field*************************************************
# want to have an artifical spike in the electric field at position along the cell

fieldexpr E_forward length=$field_len+$cell_start radius=$cell_radius Ez=$E_field_magnitude 

place E_forward z=$position+($field_len/2)

********************************Setting up the beam************************************

# mean momentum value chosen for Gaussian beam
param Ek=1e-4 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-$cell_start sigmaX=0 sigmaY=0 meanMomentum=$P sigmaP=0.*$P nEvents=10000 particle=mu+

************************Setting up the tuples*****************************************

fieldntuple field file=field z=10,1010,10 format=ascii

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
* Electric field = 45.6 kV/m
* Input energy = 100 eV

<img width="402" height="287" alt="image" src="https://github.com/user-attachments/assets/84c46ed7-c5c7-4da7-b213-ac438f107601" />

![energy_v_time_log](https://github.com/user-attachments/assets/acfc3bf1-aca5-4bd1-829a-28891e0b8e41)

## With magnetic field 

<img width="454" height="341" alt="image" src="https://github.com/user-attachments/assets/4f2a1692-a00d-411f-9c1f-ef69239dd1c6" />

![energy_v_time_log](https://github.com/user-attachments/assets/7b2c5424-52ff-4596-ac72-1573d10edd2e)



## Run two 

In this run the equilibrium energy of 1 keV was reached 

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
param -unset E_field_magnitude=0.0456

param -unset factor=0.0
param -unset position=$cell_start+($cell_length*$factor)
param -unset field_len=$cell_length-($position-$cell_start)

****************************Placing the gas cell*************************************

# define He-4 gas at some density and temperature
material He Z=2 A=$MHe state=g density=$He_density temperature=$He_temp pressure=$Pressure

# creating the gas cell and placing the cell
tubs gas_cell outerRadius=$cell_radius length=$cell_length material=He color=0,1,0
place gas_cell z=$cell_start+($cell_length/2) 

*****************************Fields****************************************************

************************Electric field*************************************************
# want to have an artifical spike in the electric field at position along the cell

fieldexpr E_forward length=$field_len+$cell_start radius=$cell_radius Ez=$E_field_magnitude 

place E_forward z=$position+($field_len/2)

********************************Setting up the beam************************************

# mean momentum value chosen for Gaussian beam
param Ek=1e-2 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-$cell_start sigmaX=0 sigmaY=0 meanMomentum=$P sigmaP=0.*$P nEvents=10000 particle=mu+

************************Setting up the tuples*****************************************

fieldntuple field file=field z=10,1010,10 format=ascii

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
* Electric field = 45.6 kV/m
* Input energy = 10 keV

<img width="389" height="282" alt="image" src="https://github.com/user-attachments/assets/e08283bf-ad7f-44ad-91da-3a89bebf8c99" />

![energy_v_time_log](https://github.com/user-attachments/assets/b37454b7-3359-4947-a5d7-4b74192c99f2)

## With magnetic field 

<img width="482" height="345" alt="image" src="https://github.com/user-attachments/assets/dd9622e7-205a-4f77-b45f-66feb6011c7b" />

![energy_v_time_log](https://github.com/user-attachments/assets/1035a88f-389c-43dd-bf2d-0d3f2d6ea0f8)



## Run three

From this run below it looks as though the muons quickly reached the unstable equilibrium and remained at this energy throughout the cell as there looks to be little deviation in the plot. 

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
param -unset E_field_magnitude=0.0456

param -unset factor=0.0
param -unset position=$cell_start+($cell_length*$factor)
param -unset field_len=$cell_length-($position-$cell_start)

****************************Placing the gas cell*************************************

# define He-4 gas at some density and temperature
material He Z=2 A=$MHe state=g density=$He_density temperature=$He_temp pressure=$Pressure

# creating the gas cell and placing the cell
tubs gas_cell outerRadius=$cell_radius length=$cell_length material=He color=0,1,0
place gas_cell z=$cell_start+($cell_length/2) 

*****************************Fields****************************************************

************************Electric field*************************************************
# want to have an artifical spike in the electric field at position along the cell

fieldexpr E_forward length=$field_len+$cell_start radius=$cell_radius Ez=$E_field_magnitude 

place E_forward z=$position+($field_len/2)

********************************Setting up the beam************************************

# mean momentum value chosen for Gaussian beam
param Ek=5e-2 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-$cell_start sigmaX=0 sigmaY=0 meanMomentum=$P sigmaP=0.*$P nEvents=10000 particle=mu+

************************Setting up the tuples*****************************************

fieldntuple field file=field z=10,1010,10 format=ascii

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
* Electric field = 45.6 kV/m
* Input energy = 50 keV

<img width="412" height="279" alt="image" src="https://github.com/user-attachments/assets/f4eef0df-1b5f-4e62-8f5f-99ead4799db7" />

![energy_v_time_log](https://github.com/user-attachments/assets/22188c3f-d483-487a-a83a-22f1adea1041)


## With magnetic field 

<img width="482" height="350" alt="image" src="https://github.com/user-attachments/assets/351dc953-fe55-4f82-b673-8cc152c97613" />

![energy_v_time_log](https://github.com/user-attachments/assets/019ce042-0b85-40de-9512-a88b5bcd849c)


