# Matching stopping powers and electric fields

To find the electric field that corresponds to a particular stopping power used the equations shown below, where $E$ was the electric field in $M V/m$, $\rho$ was the density of helium in the gas cell in $g/cm^3$ and $S$ was the stopping power in $MeV cm^2/g$. For run one and two the corresponding electric was found for stopping powers 50 and 1000 $MeV cm^2/g$. 

$E = S \rho \times 100$

## Run one 
This run was done for a pressure of $60 \ mbar$, and temperature $10 \ K$ this corresponded to electrics fields : $E = 1.45 , \ 28.89 \ MV/m$ calculated using the equation shown above. For these simulations the electric field begins from the middle of the cell and continues to the end of the cell. The bash script used to carry this simulation is shown below as well as the input file. 

<details>
<summary>sample_stp.sh</summary>

```bash
# !/bin/bash

electric_fields="1.445 28.891"

for electric in $electric_fields
do

    # makes directory for stopping power
    mkdir $electric

    # moves into the directory for stopping power being sampled
    cd $electric

    # coping the input file into the directory corresponds to stopping power being run
    cp -r ../low_energy.g4bl ../BEAM_100K.txt .

    # prints the current working directory
    pwd 

    # prints which radiusthe simulation is being run with 
    echo "Running simulation for electric field = "$electric 

    # runs simulation in the correct radius directory
    apptainer run --app g4blmpi ~/g4blmpi_muoncooling_20250821.sif 16 low_energy.g4bl E_field_magnitude=$electric > g4_out

    # move to previous directory
    cd ..
done
```


</details>

<details>
<summary>low_energy.g4bl</summary>

```
* produces a He-4 gas cell, with a degrader of chosen width and material 
* using a BLtrack file for the beam and has a simple solenoidal field
*
* creates a zntuple, timentuple, profile ntuple, and a beamlossntuple 

physics muCool list=0 disable=Decay
trackcuts keep=mu+ maxTime=1e+9 steppingVerbose=1

param epsMax=1e-3
reference particle=mu+ beamZ=0.0 referenceMomentum=1.0

**********************************Parameters******************************************

param for_file=0

*******************************Beam file**********************************************

param beam_filename=BEAM_100K.txt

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
param He_temp=10

# 50 mbar, converted to atm 
param -unset Pressure=60/1013 
param He_density=($Pressure*$MHe)/($R*$He_temp)

****************************Degrader**************************************************

* degrader thickness in mm

# in mm
param -unset degrader_thickness=0.88

# in K
param degrader_temp=298

*****************************Fields*************************************************

# magnetic fields
param sol_inner_R=$cell_radius+0.1 
param sol_outer_R=$sol_inner_R+2

# electric field / MV/m
param -unset E_field_magnitude=0.1

param -unset factor=0.5
param -unset position=$cell_start+($cell_length*$factor)

****************************Placing the gas cell*************************************

# define He-4 gas at some density and temperature
material He Z=2 A=$MHe state=g density=$He_density temperature=$He_temp pressure=$Pressure

# creating the gas cell and placing the cell
tubs gas_cell outerRadius=$cell_radius length=$cell_length material=He color=0,1,0
place gas_cell z=$cell_start+($cell_length/2) 

*******************************Placing the degrader************************************

# defining the degrader and placing the degrader
tubs degrader outerRadius=$cell_radius length=$degrader_thickness material=MYLAR color=1,0,0 
place degrader z=0.9*$cell_start

*****************************Fields****************************************************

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

************************Electric field*************************************************
# want to have an artifical spike in the electric field at position along the cell

fieldexpr E_forward length=$cell_length-($position-$cell_start) radius=$cell_radius Ez=$E_field_magnitude 

place E_forward z=$position

********************************Setting up the beam************************************

# more realistic beam
beam ASCII file=$beam_filename beamZ=-$cell_start nEvents=5000

particlecolor mu+=1,0,0

************************Setting up the tuples*****************************************

**************************zntuple*****************************************************

zntuple zloop=$cell_start:($cell_start+$cell_length):10 format=asciiExtended

***********************beamlossntuple trace profile***********************************

beamlossntuple $He_density filename=beamloss require=(z>$cell_start&&z<$cell_start+$cell_length&&(Pz*Pz+Py*Py+Px*Px)<0.0000000001&&PDGid==-13&&(x*x+y*y<$cell_radius*$cell_radius)) format=asciiExtended

if $for_file
 trace nTrace=1000 oneNTuple=1 require=(PDGid==-13) format=for009.dat
else
 trace nTrace=1000 oneNTuple=1 require=(PDGid==-13) format=asciiExtended
endif 

profile filename=profile.txt particle=mu+ zloop=$cell_start:($cell_start+$cell_length):10 coordinates=centerline

*****************************timentuples***********************************************

do tim 0 1000
  timentuple time_output file=time_output time=$tim format=asciiExtended referenceParticle=1
enddo 

```


</details>

The stopping distributions for the two stopping powers is shown below, the main difference between the two stopping powers is that it appears all the muons in the cell are stopped by less than 300 mm for $S = 1000 \ MeV cm^2/g$ whereas $S = 50 \ MeV cm^2/ g$ has a larger distribution, with the most muons being stopped early in the cell, less than 250 mm and another bunch stopped in the last 200 mm of cell. It looks that for $S = 1000 \ MeV cm^2/g$ the muons stop before reaching the electric field this could be because the stopping power force is too large that the muons are unable to move much through the cell, this suggests it is too high. Whereas for $S = 50 \ MeV cm^2/g$ the muons appear to be able to reach the electric field

<img width="690" height="285" alt="run_one_stopp" src="https://github.com/user-attachments/assets/84c22caa-9ef2-444e-8ad9-c5c10761232e" />

### Time distributions from beamlossntuple

<img width="491" height="344" alt="time_distribution_of_stopping_run_one_1 4" src="https://github.com/user-attachments/assets/df6d3654-8114-41cb-bebc-15214c7caa44" />

<img width="493" height="344" alt="time_distribution_of_stopping_run_one_28" src="https://github.com/user-attachments/assets/468ac84e-0027-4a78-979a-9d69b988f60d" />

### Time distributions from end of the cell zntuple z = 1010 mm

<img width="533" height="385" alt="time_distrib_run_one_1 4_z_1010" src="https://github.com/user-attachments/assets/68c3b08e-33b3-44d7-8177-e33264dd35df" />

<img width="585" height="377" alt="time_distrib_run_one_28_z_1010" src="https://github.com/user-attachments/assets/6de84385-f018-47eb-ab4a-f11b17965aa7" />

## Run two 
This run was done for a pressure of $50 \ mbar$, and temperature $10 \ K$ this corresponded to electrics fields : $E = 1.20 , \ 24.08 \ MV/m$ calculated using the equation shown above. As for run one the electric field begins from the middle of the cell and continues until the end. The bash script used for this simulation is shown below with the input file too. 

<details>
<summary>sample_stp_two.sh</summary>

```bash
# !/bin/bash

electric_fields="1.204 24.076"

for electric in $electric_fields
do

    # makes directory for stopping power
    mkdir $electric

    # moves into the directory for stopping power being sampled
    cd $electric

    # coping the input file into the directory corresponds to stopping power being run
    cp -r ../low_energy.g4bl ../BEAM_100K.txt .

    # prints the current working directory
    pwd 

    # prints which radiusthe simulation is being run with 
    echo "Running simulation for electric field = "$electric 

    # runs simulation in the correct radius directory
    apptainer run --app g4blmpi ~/g4blmpi_muoncooling_20250821.sif 16 low_energy.g4bl E_field_magnitude=$electric > g4_out

    # move to previous directory
    cd ..
done
```


</details>

<details>
<summary>low_energy.g4bl</summary>

```
* produces a He-4 gas cell, with a degrader of chosen width and material 
* using a BLtrack file for the beam and has a simple solenoidal field
*
* creates a zntuple, timentuple, profile ntuple, and a beamlossntuple 

physics muCool list=0 disable=Decay
trackcuts keep=mu+ maxTime=1e+9 steppingVerbose=1

param epsMax=1e-3
reference particle=mu+ beamZ=0.0 referenceMomentum=1.0

**********************************Parameters******************************************

param for_file=0

*******************************Beam file**********************************************

param beam_filename=BEAM_100K.txt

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
param He_temp=10

# 50 mbar, converted to atm 
param -unset Pressure=50/1013 
param He_density=($Pressure*$MHe)/($R*$He_temp)

****************************Degrader**************************************************

* degrader thickness in mm

# in mm
param -unset degrader_thickness=0.88

# in K
param degrader_temp=298

*****************************Fields*************************************************

# magnetic fields
param sol_inner_R=$cell_radius+0.1 
param sol_outer_R=$sol_inner_R+2

# electric field / MV/m
param -unset E_field_magnitude=0.1

param -unset factor=0.5
param -unset position=$cell_start+($cell_length*$factor)

****************************Placing the gas cell*************************************

# define He-4 gas at some density and temperature
material He Z=2 A=$MHe state=g density=$He_density temperature=$He_temp pressure=$Pressure

# creating the gas cell and placing the cell
tubs gas_cell outerRadius=$cell_radius length=$cell_length material=He color=0,1,0
place gas_cell z=$cell_start+($cell_length/2) 

*******************************Placing the degrader************************************

# defining the degrader and placing the degrader
tubs degrader outerRadius=$cell_radius length=$degrader_thickness material=MYLAR color=1,0,0 
place degrader z=0.9*$cell_start

*****************************Fields****************************************************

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

************************Electric field*************************************************
# want to have an artifical spike in the electric field at position along the cell

fieldexpr E_forward length=$cell_length-($position-$cell_start) radius=$cell_radius Ez=$E_field_magnitude 

place E_forward z=$position

********************************Setting up the beam************************************

# more realistic beam
beam ASCII file=$beam_filename beamZ=-$cell_start nEvents=5000

particlecolor mu+=1,0,0

************************Setting up the tuples*****************************************

**************************zntuple*****************************************************

zntuple zloop=$cell_start:($cell_start+$cell_length):10 format=asciiExtended

***********************beamlossntuple trace profile***********************************

beamlossntuple $He_density filename=beamloss require=(z>$cell_start&&z<$cell_start+$cell_length&&(Pz*Pz+Py*Py+Px*Px)<0.0000000001&&PDGid==-13&&(x*x+y*y<$cell_radius*$cell_radius)) format=asciiExtended

if $for_file
 trace nTrace=1000 oneNTuple=1 require=(PDGid==-13) format=for009.dat
else
 trace nTrace=1000 oneNTuple=1 require=(PDGid==-13) format=asciiExtended
endif 

profile filename=profile.txt particle=mu+ zloop=$cell_start:($cell_start+$cell_length):10 coordinates=centerline

*****************************timentuples***********************************************

do tim 0 1000
  timentuple time_output file=time_output time=$tim format=asciiExtended referenceParticle=1
enddo 
```


</details>

The stopping distributions for the stopping powers are shown below, these distributions are very similar to those seen in run one which is expected as the only change is the pressure, which was only a $10 \ mbar$ difference.

<img width="689" height="300" alt="run_two_stopp" src="https://github.com/user-attachments/assets/b994ba92-188b-4722-b556-f4cce6cc5ac4" />

<img width="504" height="352" alt="time_distribution_of_stopping_run_two_1 2" src="https://github.com/user-attachments/assets/6510fa77-f23a-47a3-9b8c-0b93980ee67a" />

<img width="490" height="361" alt="time_distribution_of_stopping_run_two_24" src="https://github.com/user-attachments/assets/d9948f9a-99c3-424c-b3ec-8541d209cff8" />



