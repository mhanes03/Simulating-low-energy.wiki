# Series of degraders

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

Planning to have the degrader every 100 mm first and so the first one would be added after 100 mm into the first cell to choose a thickness decided to look at the distribution at this length. It looks as though most muons are between 1 and 1.6 MeV with a spike at about 1.2 MeV. 

<img width="496" height="362" alt="image" src="https://github.com/user-attachments/assets/f7e9355c-509d-4d09-913c-219f899c27a3" />


## Using 10 microns 

<img width="720" height="256" alt="image" src="https://github.com/user-attachments/assets/172d6374-7e79-40ab-bbf3-36ce6db06f65" />


Chose to use 10 microns as this was an order of magnitude lower than the initial degrader which was able to lower the average energy by approximately half. The degrader was placed 100 mm into the cell 

### z = 120 mm (after the degrader)

<img width="496" height="351" alt="image" src="https://github.com/user-attachments/assets/8df7f25a-9407-4d73-8540-fe4c331120d4" />


### z = 100 mm (before the degrader)

<img width="495" height="345" alt="image" src="https://github.com/user-attachments/assets/b8101bb9-4419-4cbb-a33b-f797e2703f76" />


Below shows the number of muons for each z position and the average energy versus z for when the third degrader was one micron, can see that the one micron seems to be having a larger impact on the average

<img width="397" height="267" alt="image" src="https://github.com/user-attachments/assets/5acd5d0a-d737-4178-a9da-ef33f7318a2f" />

<img width="397" height="267" alt="image" src="https://github.com/user-attachments/assets/92166251-b346-442b-b904-ac6cb65d41d4" />


Below shows the same but for five microns which shows the same trend with a larger drop in the average energy 

<img width="392" height="267" alt="image" src="https://github.com/user-attachments/assets/74694e1a-7a54-4f5e-ba04-566bdc691c85" />

<img width="392" height="267" alt="image" src="https://github.com/user-attachments/assets/8baac2ba-0ab8-4dd6-af46-b7a0c286c84a" />


## With 80 microns 

### z = 100 mm (behind the degrader)

<img width="507" height="357" alt="image" src="https://github.com/user-attachments/assets/4aa5a9cb-268f-4488-9676-3523a3b914f4" />

### z = 120 mm (after the degrader)

<img width="505" height="352" alt="image" src="https://github.com/user-attachments/assets/fcafd1bb-e3d3-4ba3-a50b-698fc881252a" />


<img width="373" height="267" alt="image" src="https://github.com/user-attachments/assets/524ab196-92d2-4b1c-b0e7-c4a2a1e34aac" />

<img width="373" height="267" alt="image" src="https://github.com/user-attachments/assets/b810267e-babd-49cb-9913-844967e2deb8" />


