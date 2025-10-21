# Changing degrader thicknesses 
To see how thick to make each degrader after each 100 mm gas cell

```
# mean momentum value chosen for Gaussian beam
param Ek=4 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-$cell_start sigmaX=0 sigmaY=0 meanMomentum=$P sigmaP=0.*$P nEvents=10000 particle=mu+

```

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/2cad6434-0db0-4deb-963c-18db1e427e58" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/768feaad-648c-48cd-86e1-b2f741777c40" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/f7e9355c-509d-4d09-913c-219f899c27a3" />


```
# mean momentum value chosen for Gaussian beam
param Ek=4 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-$cell_start sigmaX=5 sigmaY=5 meanMomentum=$P sigmaP=0.*$P nEvents=10000 particle=mu+
```

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/68df9a44-3dbe-4118-b65e-a3367398847c" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/516d93dc-e75a-48a4-9c16-062827eadd97" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/4d82473d-2f1a-4a66-adc7-9d2eb815e3be" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/468bca44-db83-4381-8ece-3b9446928f1c" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/9baeb531-df32-4973-8a7e-d74182f577c3" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/2cab3292-16e0-406e-a73b-562aa159e82e" />

![energy_dist](https://github.com/user-attachments/assets/ad362fd4-8f5c-4230-bba6-b0dd56790873)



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

param -unset degrader2_thickness=0.005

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

beam gaussian beamZ=-$cell_start sigmaX=5 sigmaY=5 meanMomentum=$P sigmaP=0.*$P nEvents=10000 particle=mu+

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


## Between 1 MeV and 2.5 MeV

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/0a7626a8-4347-4c00-8caa-9e556597eec3" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/77d5625b-2a92-4beb-91dc-bfdbd21b7af4" />


## Run one 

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
tubs gas_cell outerRadius=$cell_radius length=$cell_length*0.1 material=He color=0,1,0
place gas_cell z=$cell_start+(($cell_length*0.1)*0.5)

# creating the gas cell and placing the cell
tubs gas_cell_three outerRadius=$cell_radius length=$cell_length*0.4 material=He color=0,1,0
place gas_cell_three z=312

# creating the gas cell and placing the cell
tubs gas_cell_two outerRadius=$cell_radius length=$cell_length*0.5 material=He color=0,0,1
#place gas_cell_two z=764

*******************************Degrader parameters**************************************
* degrader thickness in mm

# in mm
param -unset degrader_thickness=0.80

param -unset degrader2_thickness=0.001

param -unset degrader3_thickness=0.05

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
#place degrader_two z=513

*****************************Fields****************************************************

************************Electric field*************************************************
# want to have an artifical spike in the electric field at position along the cell

fieldexpr E_backward length=$cell_length*0.1 radius=$cell_radius Ez=-$E_field_magnitude_back


#fieldexpr E_forward length=$cell_start+$cell_length*0.5 radius=$cell_radius Ez=$E_field_magnitude_for 

#place E_forward z=$cell_start*1.2+($cell_length)*0.75
place E_backward z=$cell_start+($cell_length*0.1)/2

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


Using the plots shown above decided to use 50 microns after 100 mm in the cell with -3.0 MV/m acting only on the first 100 mm this was so could see the impact of the degrader on the beam after it had been slowed by the electric field and the initial degrader. 


<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/07e1e40b-3f70-496b-b85c-9e1c9746e873" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/4454bdab-cb4e-4090-a8ff-da1b28632b98" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/25a8218a-3a1b-4138-9da7-4043dc6bda69" />


### Without 50 microns

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/4d82473d-2f1a-4a66-adc7-9d2eb815e3be" />

## Run two 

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
param -unset E_field_magnitude_back2=2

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
tubs gas_cell_two outerRadius=$cell_radius length=$cell_length*0.5 material=He color=0,0,1
#place gas_cell_two z=764

*******************************Degrader parameters**************************************
* degrader thickness in mm

# in mm
param -unset degrader_thickness=0.80

param -unset degrader2_thickness=0.001

param -unset degrader3_thickness=0.05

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
#place degrader_two z=513

*****************************Fields****************************************************

************************Electric field*************************************************
# want to have an artifical spike in the electric field at position along the cell

fieldexpr E_backward length=$cell_length*0.1 radius=$cell_radius Ez=-$E_field_magnitude_back

fieldexpr E_backward2 length=$cell_length*0.1 radius=$cell_radius Ez=-$E_field_magnitude_back2

#fieldexpr E_forward length=$cell_start+$cell_length*0.5 radius=$cell_radius Ez=$E_field_magnitude_for 

#place E_forward z=$cell_start*1.2+($cell_length)*0.75
place E_backward z=$cell_start+($cell_length*0.1)/2
place E_backward2 z=162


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

Chose to lower the field after the second 50 micron degrader and so lowered it to -2 MV/m so that the muons lose approximately 0.2 MeV 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/26254e4f-2ad0-439f-9ac8-6fb00c5b81a4" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/8c556654-ea1a-4be2-89c6-a1a6ac1b1a91" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/8bc279d1-f79b-4da3-b4f3-bcd0d702775b" />



