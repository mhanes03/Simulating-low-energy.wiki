## 200 eV equilibrium 

### Using parameters from papers 

Used the parameters quoted in [1] and [2] which aimed for an equilibrium energy around 200 eV. The equilibrium is illustrated in the figure from the source below, the equilibrium is slightly less than 300 eV because of effective charge. 

$S(T_{eq}) = \eta(T_{eq}) \frac{E}{\rho} = 64.2 \ MeV  \ cm^{2} /g $

$\eta(T_{eq}) = 0.86 $


<img width="373" height="263" alt="plot_from_yu_bau" src="https://github.com/user-attachments/assets/5332d687-9e03-48dd-9f2e-4b6c28b547fd" />

When running these parameters with the input file shown below it gave the distributions in the multiplot. Can see that the mean energy is approximately 200 eV by 100 mm and broadens as z increases. There is large bunch that seem to appear below 150 eV. 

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
param -unset He_density=($Pressure*$MHe)/($R*$He_temp)

*****************************Fields*************************************************

# magnetic fields
param sol_inner_R=$cell_radius+0.1 
param sol_outer_R=$sol_inner_R+2

# electric field / MV/m
param -unset E_field_magnitude=0.00625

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
param -unset Ek=0.01 
param M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-$cell_start sigmaX=0 sigmaY=0 meanMomentum=$P sigmaP=0.*$P nEvents=10000 particle=mu+

************************Setting up the tuples*****************************************

fieldntuple field file=field z=10,1010,10 format=ascii

**************************zntuple*****************************************************

zntuple zloop=$cell_start:($cell_start+$cell_length):10 format=ascii

***********************beamlossntuple trace profile***********************************

profile filename=profile.txt particle=mu+ zloop=-$cell_start:($cell_start+$cell_length):10 coordinates=centerline

*****************************timentuples***********************************************

```


</details>

<img width="466" height="328" alt="image" src="https://github.com/user-attachments/assets/3a6bec4f-b343-4364-9c10-51ce5517f0f3" />


### Using 50 mbar instead of 5 mbar 

* Used the ratio of the electric field and density of helium that balanced with the stopping power to give an equilibrium of ~ 200 eV 
* This meant the voltage also increased by a factor of 10 to 0.0625 MV/m 
* The breakdown voltage for 50 mbar over 300 mm was 0.072 MV/m this means the voltage is below the breakdown voltage 

<img width="466" height="328" alt="image" src="https://github.com/user-attachments/assets/3ee3436e-30f9-41ef-9875-2134b0b539b0" />

* Both the parameters reached the same equilibrium value, but over different distances with the 50 mbar reaching equilibrium in shorter z distance than 5 mbar 
* Though the time it takes to reach equilibrium are similar 

### 50 mbar versus 5 mbar 

* 30 mm is when equilibrium is reached by 50 mbar first and this similar to the distribution at 200 mm for 5 mbar 
* The higher pressure has reached an equilibrium in a shorter distance 
* Comparing the time distributions the 50 mbar is much sharper and 5 mbar is very broad 
* Suggests the number density of the gas may impact the time spread and how long it takes for most of the muons to reach equilibrium. This may be because a higher number density means more collisions per unit time and so more muons have the chance to lose energy sooner reach equilibrium with the electric field. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/d302e321-e570-4eb9-b8e8-f41633a07c3f" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/1ede7b4c-9458-44c8-a22d-7a5be7ed89be" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/3c4a521b-20db-4631-9160-efcd95b3ca16" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/4ccab2a4-8f68-4751-b15f-c1e5b80452dd" />


### 12 mbar 

* Should produce equilibrium energy of ~ 0.4 eV 
* Though the energy spread looks larger than this as seen below 
* Very few muons make it to 300 mm, only two making it there 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/5d645646-34d3-4b30-a376-41d99571b859" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/e65e7d2b-e6f8-4cdd-b052-82644311789c" />

