# Broadening gaussian beam 

From the previous able to construct beams with a spread that should be able to reach equilibrium

## Run one 

```
# mean momentum value chosen for Gaussian beam
param Ek=5e-4 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-$cell_length+10 sigmaX=0 sigmaY=0 meanMomentum=$P sigmaP=0.25*$P nEvents=10000 particle=mu+
```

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
param He_temp=293

# 60 mbar, converted to atm 
param -unset Pressure=5/1013 
param He_density=($Pressure*$MHe)/($R*$He_temp)

*****************************Fields*************************************************

# magnetic fields
param sol_inner_R=$cell_radius+0.1 
param sol_outer_R=$sol_inner_R+2

# electric field / MV/m
param -unset E_field_magnitude=6.25e-3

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
param Ek=5e-4 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-$cell_length+10 sigmaX=0 sigmaY=0 meanMomentum=$P sigmaP=0.25*$P nEvents=10000 particle=mu+

************************Setting up the tuples*****************************************

fieldntuple field file=field z=10,1010,10 format=ascii

**************************zntuple*****************************************************

zntuple zloop=$cell_start:($cell_start+$cell_length):10 format=asciiExtended

***********************beamlossntuple trace profile***********************************

beamlossntuple $He_density filename=beamloss require=(z>$cell_start&&z<$cell_start+$cell_length&&(Pz*Pz+Py*Py+Px*Px)<0.0000000001&&PDGid==-13&&(x*x+y*y<$cell_radius*$cell_radius)) format=asciiExtended

profile filename=profile.txt particle=mu+ zloop=-$cell_start:($cell_start+$cell_length):10 coordinates=centerline

*****************************timentuples***********************************************

do tim 0 1000
  timentuple time_output file=time_output time=$tim format=asciiExtended referenceParticle=1
enddo
```



</details>

* Pressure = 5 mbar
* Temperature = 293 K 
* Electric field = 6.25 kV/m  
* Input beam = 500 eV

<img width="393" height="277" alt="25%_width" src="https://github.com/user-attachments/assets/289094a0-4aed-437a-a715-a4b70022e5f0" />

![energy_v_time_log](https://github.com/user-attachments/assets/a73ef508-6f2d-4036-8838-69ac52af1693)


### With magnetic field 

![energy_v_time_log](https://github.com/user-attachments/assets/a9649899-122e-4a7d-b3a8-4e1e1800c239)

<img width="471" height="344" alt="image" src="https://github.com/user-attachments/assets/ed7c3abc-e631-409c-adca-e52d8a3d714c" />

## Run two 

From the average energy versus position plot can see that the equilibrium energy reached was lower than the energy reached in run one, from the energy versus time gif can see that there are muons at approximately 300 eV later into the cell but there was a spread of energy below 100 eV, and so these may be dragging the average energy down. 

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
param He_temp=293

# 60 mbar, converted to atm 
param -unset Pressure=60/1013 
param He_density=($Pressure*$MHe)/($R*$He_temp)

*****************************Fields*************************************************

# magnetic fields
param sol_inner_R=$cell_radius+0.1 
param sol_outer_R=$sol_inner_R+2

# electric field / MV/m
param -unset E_field_magnitude=7.5e-2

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
param Ek=5e-4 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-$cell_length+10 sigmaX=0 sigmaY=0 meanMomentum=$P sigmaP=0.25*$P nEvents=10000 particle=mu+

************************Setting up the tuples*****************************************

fieldntuple field file=field z=10,1010,10 format=ascii

**************************zntuple*****************************************************

zntuple zloop=$cell_start:($cell_start+$cell_length):10 format=asciiExtended

***********************beamlossntuple trace profile***********************************

beamlossntuple $He_density filename=beamloss require=(z>$cell_start&&z<$cell_start+$cell_length&&(Pz*Pz+Py*Py+Px*Px)<0.0000000001&&PDGid==-13&&(x*x+y*y<$cell_radius*$cell_radius)) format=asciiExtended

profile filename=profile.txt particle=mu+ zloop=-$cell_start:($cell_start+$cell_length):10 coordinates=centerline

*****************************timentuples***********************************************

do tim 0 1000
  timentuple time_output file=time_output time=$tim format=asciiExtended referenceParticle=1
enddo 
```


</details>

* Pressure = 60 mbar
* Temperature = 293 K 
* Electric field = 75.4 kV/m  
* Input beam = 500 eV

![energy_v_time_log](https://github.com/user-attachments/assets/a34b4298-2d6e-4605-bd8f-3d10e65c128b)


<img width="402" height="282" alt="higher_press_25%" src="https://github.com/user-attachments/assets/93c2bf08-f977-4571-8a89-6a95d0abf8fd" />


## With magnetic field 

![energy_v_time_log](https://github.com/user-attachments/assets/7f43ed3e-a70c-4d37-a18b-fd2d89d09423)

<img width="382" height="267" alt="image" src="https://github.com/user-attachments/assets/6e9d6b46-ce73-43e1-a5c2-94fc1da7c472" />


## Run three 

This run introduced a 50 % spread for the momentum to see how the muons were captured, it was defined as shown in the snippet below.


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
param He_temp=293

# 60 mbar, converted to atm 
param -unset Pressure=5/1013 
param He_density=($Pressure*$MHe)/($R*$He_temp)

*****************************Fields*************************************************

# magnetic fields
param sol_inner_R=$cell_radius+0.1 
param sol_outer_R=$sol_inner_R+2

# electric field / MV/m
param -unset E_field_magnitude=6.25e-3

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
param Ek=5e-4 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-$cell_length+10 sigmaX=0 sigmaY=0 meanMomentum=$P sigmaP=0.5*$P nEvents=10000 particle=mu+

************************Setting up the tuples*****************************************

fieldntuple field file=field z=10,1010,10 format=ascii

**************************zntuple*****************************************************

zntuple zloop=$cell_start:($cell_start+$cell_length):10 format=asciiExtended

***********************beamlossntuple trace profile***********************************

beamlossntuple $He_density filename=beamloss require=(z>$cell_start&&z<$cell_start+$cell_length&&(Pz*Pz+Py*Py+Px*Px)<0.0000000001&&PDGid==-13&&(x*x+y*y<$cell_radius*$cell_radius)) format=asciiExtended

profile filename=profile.txt particle=mu+ zloop=-$cell_start:($cell_start+$cell_length):10 coordinates=centerline

*****************************timentuples***********************************************

do tim 0 1000
  timentuple time_output file=time_output time=$tim format=asciiExtended referenceParticle=1
enddo 
```



</details>

* Pressure = 5 mbar
* Temperature = 293 K 
* Electric field = 6.25 kV/m  
* Input beam = 500 eV 


```
********************************Setting up the beam************************************

# mean momentum value chosen for Gaussian beam
param Ek=5e-4 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-$cell_length+10 sigmaX=0 sigmaY=0 meanMomentum=$P sigmaP=0.5*$P nEvents=10000 particle=mu+

```


![energy_v_time_log](https://github.com/user-attachments/assets/7519ec52-822c-4b7c-a9db-21dd1c0d1ca4)

<img width="411" height="285" alt="50%_width" src="https://github.com/user-attachments/assets/75a8f31c-306c-4077-859c-d1403bf20ca6" />


## With magnetic field 


## Different equilibrium energy 

## Run one 

In [1] they described a frictional cooling scheme that used the parameters below, these aimed to achieve a higher equilibrium energy of 1 keV. In the simulations run they used a gaussian beam with a mean input energy of 5 keV with a 20 % spread and 20 mm x and y sigmas. Aim is to first simulate this with a monochromatic beam at the same mean kinetic energy and then introduce the spread. 

* Pressure = 5 mbar
* Temperature = 290 K 
* Electric field = 32 kV/m  
* Input beam = 5 keV

<img width="502" height="350" alt="diff_eqm_energy" src="https://github.com/user-attachments/assets/a46b5cc8-4685-423f-a72f-02d8a57e4f3d" />

![energy_v_time_log](https://github.com/user-attachments/assets/cfbcb692-1df5-4e95-8720-73db3e25b9e7)


## Run two 

This was the run using the parameters above but with the spread described in [1] implemented as shown below, but when using this beam the system could not reach the equilibrium energy of approximately 1 keV. Instead the energy appears to increase at approximately 200 mm after decreasing towards the equilibrium.  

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
param -unset E_field_magnitude=0.032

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
param Ek=5e-3 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-$cell_length+10 sigmaX=20 sigmaY=20 meanMomentum=$P sigmaP=0.2*$P nEvents=10000 particle=mu+

************************Setting up the tuples*****************************************

fieldntuple field file=field z=10,1010,10 format=ascii

**************************zntuple*****************************************************

zntuple zloop=$cell_start:($cell_start+$cell_length):10 format=asciiExtended

***********************beamlossntuple trace profile***********************************

beamlossntuple $He_density filename=beamloss require=(z>$cell_start&&z<$cell_start+$cell_length&&(Pz*Pz+Py*Py+Px*Px)<0.0000000001&&PDGid==-13&&(x*x+y*y<$cell_radius*$cell_radius)) format=asciiExtended

profile filename=profile.txt particle=mu+ zloop=-$cell_start:($cell_start+$cell_length):10 coordinates=centerline

*****************************timentuples***********************************************

do tim 0 1000
  timentuple time_output file=time_output time=$tim format=asciiExtended referenceParticle=1
enddo 
```



</details>

```
********************************Setting up the beam************************************

# mean momentum value chosen for Gaussian beam
param Ek=5e-3 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-$cell_length+10 sigmaX=20 sigmaY=20 meanMomentum=$P sigmaP=0.2*$P nEvents=10000 particle=mu+

```


<img width="478" height="356" alt="image" src="https://github.com/user-attachments/assets/119c783e-ff78-4327-81ae-406c7f020a61" />

![energy_v_time_log](https://github.com/user-attachments/assets/621e60f5-9b1b-4235-8df3-061da2ed394c)



1. Li Y, Bao Y, Fan R, Li X, Ning C, Tong X, et al. Moderation of Positive Muons by Helium Gas. 10th Int Particle Accelerator Conf (IPAC’19), Melbourne, Australia, 19-24 May 2019. 2019 Nov 1;1350(1):3667–9.