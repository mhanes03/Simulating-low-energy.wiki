# Equilibrium energy 

To reach equilibrium energy using frictional cooling wanted to use the parameters identified in [1,2] and shown in the plot below from these sources. Chose to do the 5 mbar and 62.5 V/cm parameters first, shown in blue below, because these would reach an equilibrium energy closer to what is wanted.

<img width="827" height="555" alt="plot_from_yu_bau" src="https://github.com/user-attachments/assets/5332d687-9e03-48dd-9f2e-4b6c28b547fd" />


1. Bao Y, Antognini A, Bertl W, Hildebrandt M, Khaw KS, Kirch K, et al. Muon Cooling: Longitudinal Compression. Physical Review Letters. 2014 Jun 4;112(22).

2. Li Y, Bao Y, Fan R, Li X, Ning C, Tong X, et al. Moderation of Positive Muons by Helium Gas. 10th Int Particle Accelerator Conf (IPAC’19), Melbourne, Australia, 19-24 May 2019. 2019 Nov 1;1350(1):3667–9.

Runs one to four use these initial parameters identified above, but use different input energies for the monochromatic beam defined like below. This was to see how far from the equilibrium the input energy had to be, so that if a higher input beam was used we would know how much the energy needed to be lowered. Run five aimed to use approximately the same stopping power as the other simulations but with a pressure of 60 mbar, as used previously. Then wanted to find the upper bound of the initial beam energy to see how moving up the stopping curve shown above affects reaching the equilibrium, these tests are runs six to 13.  

```
# mean momentum value chosen for Gaussian beam
param Ek=1e-4 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-$cell_length+10 sigmaX=0 sigmaY=0 meanMomentum=$P sigmaP=0.*$P nEvents=10000 particle=mu+
```

Overall, the parameters P = 5 mbar E = 62.5 V/cm which correspond to a stopping power of approximately 76 $MeV cm^2/g$ were able to reach equilibrium if the input energy was between 200 eV and 10 keV. This suggested that for the parameters of the cell the muons couldn't reach equilibrium if their energy was past the Bragg peak. But before the peak was still able to reach equilibrium with the electric field because the muons would lose energy due to the stopping power and then meet the electric field after losing energy and be able to reach equilibrium. This suggests may need a larger stopping power to reach the equilibrium past the Bragg peak. 

## Run one 

<details>

<summary>run_one.g4bl</summary>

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

beam gaussian beamZ=-$cell_length+10 sigmaX=0 sigmaY=0 meanMomentum=$P sigmaP=0.*$P nEvents=10000 particle=mu+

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
* Electric field = 6.25 kV/m 
* Input energy of beam = 500 eV 
* Temperature = 293 K

<img width="412" height="282" alt="run_one_p_5mbar_6 25kvm" src="https://github.com/user-attachments/assets/00acbab0-db10-44da-88fd-92b4d78546c9" />

![energy_v_time_log](https://github.com/user-attachments/assets/2d3719a9-9d7d-4f34-af0d-724ba6731733)

From this run it looks as though the system is achieving an average energy that matches the equilibrium energy shown in the average energy versus position plot, with a constant average after approximately 150 mm. The energy versus time gif as a function of z along the gas cell shows that there is a spread of energy, especially at the start of the cell that narrows after 90 mm in. It looks from the gif that as it moves through the cell that muons are lost, there are no muons in the beamloss tuple. This suggests that they are not stopping completely but instead they are moving too slow to reach the end of the cell and so the only muons seen in the gif near the end of the cell are the high energy ones. Most of the muons appear to move together through the cell. 

## Run two 

<details>

<summary>run_two.g4bl</summary>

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
param Ek=4e-4 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-$cell_length+10 sigmaX=0 sigmaY=0 meanMomentum=$P sigmaP=0.*$P nEvents=10000 particle=mu+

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
* Electric field = 6.25 kV/m 
* Input energy = 400 eV
* Temperature = 293 K

<img width="391" height="273" alt="run_two_p_mbar_6 25kvm" src="https://github.com/user-attachments/assets/bf908f00-47a2-4c34-8d9b-53df476f6eb0" />

![energy_v_time_log](https://github.com/user-attachments/assets/ab0f5d46-0cd5-4cbc-bf5f-bc248110e66f)

Like run one this run was able to reach the equilibrium energy shown in the average energy versus position plot also after approximately 150 mm 

## Run three

<details>

<summary>run_three.g4bl</summary>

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
param Ek=2e-4 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-$cell_length+10 sigmaX=0 sigmaY=0 meanMomentum=$P sigmaP=0.*$P nEvents=10000 particle=mu+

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
* Electric field = 6.25 kV/m 
* Input energy = 100 eV
* Temperature = 293 K

<img width="386" height="286" alt="run_three_input_100" src="https://github.com/user-attachments/assets/2c7c5427-5d00-4b1d-9866-50cd1813929a" />

The system did not reach equilibrium energy and muons seemed to stop 10 mm into the cell as shown in the plot above of the average energy versus position in the cell. This suggests this input energy was too low and the muons could not gain enough energy to reach approximately 300 eV. 

## Run four

<details>

<summary>run_four.g4bl</summary>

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
param -unset Pressure=12/1013 
param He_density=($Pressure*$MHe)/($R*$He_temp)

*****************************Fields*************************************************

# magnetic fields
param sol_inner_R=$cell_radius+0.1 
param sol_outer_R=$sol_inner_R+2

# electric field / MV/m
param -unset E_field_magnitude=6.875e-3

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
param Ek=3e-6 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-$cell_length+10 sigmaX=0 sigmaY=0 meanMomentum=$P sigmaP=0.*$P nEvents=10000 particle=mu+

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
* Electric field = 6.25 kV/m 
* Input energy = 200 eV
* Temperature = 293 K

<img width="412" height="282" alt="run_four_p_5mbar_6 25kvm" src="https://github.com/user-attachments/assets/5e7c5a37-2f2c-4931-b627-f7415b92b0ab" />

![energy_v_time_log](https://github.com/user-attachments/assets/3f080ea4-14d1-4feb-8163-4ec80e0e70ba)

## Run five 

<details>

<summary>run_five.g4bl</summary>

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
param Ek=4e-4 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-$cell_length+10 sigmaX=0 sigmaY=0 meanMomentum=$P sigmaP=0.*$P nEvents=10000 particle=mu+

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
* Electric field = 7.5 E-2 MV/m 
* Input energy = 400 eV
* Temperature = 293 K

<img width="397" height="283" alt="run_five_p_60mbar_7 5vm" src="https://github.com/user-attachments/assets/68906b5c-5b8e-4b6c-8e4c-abffa0e0e60d" />

![energy_v_time_log](https://github.com/user-attachments/assets/8e4d38d6-1db0-4e82-99a6-cdff6527b78b)

This run was the parameters used previously but scaled so that the pressure was 60 mbar, and so the electric field was also scaled by 12. This was able to reach an equilibrium energy, the energy loss though seems more dramatic than lower pressure which may be because it is a higher density for muons to move through. This created a larger energy spread for the first 100 mm than the other runs seen in the energy versus time gif above. The average energy that the muons achieve seems to be lower than what was expected for this stopping power not sure why that is.

## Run six

Runs six to 13 saw the input energy increased to find the upper limit of that would still reach equilibrium, and from each of the energy versus time gifs as a function of z an increase in energy spread was seen as input energy increased. The time spread seemed to increase as the energy increased, this may be because of how the stopping power changed for each of the input energies, and so the muon may have had more interactions with helium and so took longer in the cell than previous runs.

<details>

<summary>run_six.g4bl</summary>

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
param Ek=9e-4 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-$cell_length+10 sigmaX=0 sigmaY=0 meanMomentum=$P sigmaP=0.*$P nEvents=10000 particle=mu+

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
* Electric field = 6.25 kV/m 
* Input energy = 900 eV
* Temperature = 293 K

<img width="470" height="338" alt="run_six_p_5mbar_6 25kvm" src="https://github.com/user-attachments/assets/d5e47f5d-6d27-4e4b-9093-d0364a35f12f" />

![energy_v_time_log](https://github.com/user-attachments/assets/c21f10d9-d631-4a6c-9798-ede75ae5ea46)

## Run seven 

<details>

<summary>run_seven.g4bl</summary>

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
param Ek=1e-3 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-$cell_length+10 sigmaX=0 sigmaY=0 meanMomentum=$P sigmaP=0.*$P nEvents=10000 particle=mu+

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
* Electric field = 6.25 kV/m 
* Input energy = 1000 eV
* Temperature = 293 K

<img width="417" height="291" alt="run_eight_p_5mbar_6 25kvm" src="https://github.com/user-attachments/assets/7f50ed81-5a2e-47f7-9168-ec017722dc31" />

![energy_v_time_log](https://github.com/user-attachments/assets/8d8c4243-fe17-4938-8599-25380b221d5b)

## Run eight 

This run did reach the expected equilibrium energy value when looking at the values from the zntuples, but when using the data from the profile ntuple the average momentum was calculated as not a number, not clear why. But as shown from the energy versus time gif below most muons sit in the correct energy region above $10^2$ after approximately 140 mm. 

<details>

<summary>run_eight.g4bl</summary>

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
param Ek=1.1e-3 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-$cell_length+10 sigmaX=0 sigmaY=0 meanMomentum=$P sigmaP=0.*$P nEvents=10000 particle=mu+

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
* Electric field = 6.25 kV/m 
* Input energy = 1100 eV
* Temperature = 293 K

![energy_v_time_log](https://github.com/user-attachments/assets/67d8fc74-ad95-4fe0-8ebb-966f2a65c6f6)

## Run nine 

<details>

<summary>run_nine.g4bl</summary>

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
param Ek=1e-2 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-$cell_length+10 sigmaX=0 sigmaY=0 meanMomentum=$P sigmaP=0.*$P nEvents=10000 particle=mu+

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
* Electric field = 6.25 kV/m 
* Input energy = 10 keV
* Temperature = 293 K

<img width="388" height="287" alt="run_nine_5mba_6 25kvm" src="https://github.com/user-attachments/assets/cbe0a369-6838-4fa5-8837-f87a149a1708" />

![energy_v_time_log](https://github.com/user-attachments/assets/7925b7a7-3d3f-470e-860d-ca03b372a07b)


## Run ten 

This run shown by the plots below was not able to reach the equilibrium energy and instead seems to lose energy to the helium, this may be because the stopping power at this energy is much higher than the electric field and to get to energy range where the electric field is comparable it would need to pass the Bragg peak at 10 keV. 

<details>

<summary>run_ten.g4bl</summary>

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
param Ek=6e-2 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-$cell_length+10 sigmaX=0 sigmaY=0 meanMomentum=$P sigmaP=0.*$P nEvents=10000 particle=mu+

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
* Electric field = 6.25 kV/m 
* Input energy = 60 keV
* Temperature = 293 K

<img width="408" height="283" alt="run_eleven+p_5mbar_6 25kvm" src="https://github.com/user-attachments/assets/e4491ac0-b45c-46b8-8daf-c90552b9d87c" />

![energy_v_time_log](https://github.com/user-attachments/assets/93493690-f19c-4dda-8566-333282a0f0de)


## Run 11

This run was also unable to reach the equilibrium energy and from the average energy versus position plot below loses energy and appears to gain energy after 700 mm. But looking at the energy versus time gif this may be because between 500 and 600 mm there are many low energy muons with energy ranges ~ $10^1 \ - \ 10^0 \ eV$ that are not present in later z slices and so could be dragging the average down, making it look like the muons gained energy when instead they are high energy muons that reached the end of the cell with few interactions with the helium. 

<details>

<summary>run_11.g4bl</summary>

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
param Ek=4e-2 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-$cell_length+10 sigmaX=0 sigmaY=0 meanMomentum=$P sigmaP=0.*$P nEvents=10000 particle=mu+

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
* Electric field = 6.25 kV/m 
* Input energy = 40 keV
* Temperature = 293 K

<img width="400" height="280" alt="run_12_p_5mbar_6 25kvm" src="https://github.com/user-attachments/assets/9f522279-ef67-4617-9d63-27ba081df1db" />


![energy_v_time_log](https://github.com/user-attachments/assets/cfedbd72-6368-4d44-86b4-0c877e18f2e0)


## Run 12

<details>

<summary>run_12.g4bl</summary>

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
param Ek=3e-2 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-$cell_length+10 sigmaX=0 sigmaY=0 meanMomentum=$P sigmaP=0.*$P nEvents=10000 particle=mu+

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
* Electric field = 6.25 kV/m 
* Input energy = 30 keV
* Temperature = 293 K

<img width="400" height="280" alt="run_12_p_5mbar_6 25kvm" src="https://github.com/user-attachments/assets/72535a86-facc-48d7-9172-0916a34adcb5" />

![energy_v_time_log](https://github.com/user-attachments/assets/38cb875e-9b64-441b-8074-f9a3df3c6bfc)


## Run 13 

<details>

<summary>run_13.g4bl</summary>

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
param Ek=2e-2 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-$cell_length+10 sigmaX=0 sigmaY=0 meanMomentum=$P sigmaP=0.*$P nEvents=10000 particle=mu+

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
* Electric field = 6.25 kV/m 
* Input energy = 20 keV
* Temperature = 293 K

<img width="398" height="278" alt="run_13_p_5mbar_6 25kvm" src="https://github.com/user-attachments/assets/71db8bf1-b319-43fc-9e22-e0da93c99307" />

![energy_v_time_log](https://github.com/user-attachments/assets/a9f7cb82-f80b-4de8-8693-9fd2b38dec7d)

From runs six to 13 the maximum input energy that still reaches equilibrium seem to about 10 keV, think this may be because on the stopping power curve above this is over the peak and so it is harder for the muon to move across. And that it can still reach the equilibrium below 10 keV because the stopping power in that region is much greater than the electric field and so the muons can quickly lose energy and then are able to reach an equilibrium with the electric field after losing the energy. 

