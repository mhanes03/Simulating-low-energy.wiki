# Adding an electric field 
https://github.com/mhanes03/Simulating-low-energy/tree/main/adding_electric_field

The input file below, low_energy.g4bl, was the input file run with a simple electric field added with the position of the field changed from starting at a quarter of the cell, half way and three-quarters of the way. The stopping distribution for comparison with no electric field is shown below. 

<img width="480" height="352" alt="no_electric_field" src="https://github.com/user-attachments/assets/b0262386-e108-4413-9bc1-fc59bcb40db2" />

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
param -unset cell_length=500.0
param -unset cell_radius=30.0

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

param -unset position=$cell_start+$cell_length/2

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

place E_forward z=position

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

## Run one 
Run one consisted of vary the position of the electric field using the bash script vary_position.sh, this script moved the simple electric field implemented by adding the snippet below. 

```
************************Electric field*************************************************
# want to have an artifical spike in the electric field at position along the cell

fieldexpr E_forward length=$cell_length-($position-$cell_start) radius=$cell_radius Ez=$E_field_magnitude 

place E_forward z=position

```

<details>
<summary>vary_position.sh</summary>


```bash
# !/bin/bash

for position in $(seq 0.25 0.25 0.75)
do

    # makes directory for position
    mkdir $position

    # moves into the directory for stopping power being sampled
    cd $position

    # coping the input file into the directory corresponds to stopping power being run
    cp -r ../low_energy.g4bl ../BEAM_100K.txt  .

    # prints the current working directory
    pwd 

    # prints which radiusthe simulation is being run with 
    echo "Running simulation for position = "$position 

    # runs simulation in the correct radius directory
    apptainer run --app g4blmpi ~/g4blmpi_muoncooling_20250821.sif 16 low_energy.g4bl factor=$position > g4_out

    # move to previous directory
    cd ..
done
```


</details>

The stopping distribution for each of the positions was plotted and these are shown below

### Starts 1/4 of cell 

<img width="493" height="345" alt="0 25_position_stopping_distr" src="https://github.com/user-attachments/assets/cab84478-3eed-4dd8-b8c7-2547ed451116" />

### Starts 1/2 of cell 

<img width="487" height="343" alt="0 50_position_stopping_distr" src="https://github.com/user-attachments/assets/64f3bcf9-36cf-4e4c-84b5-bab6d3ed173b" />

### Starts 3/4 of cell

<img width="486" height="362" alt="0 75_position_stopping_distr" src="https://github.com/user-attachments/assets/db79b3fa-a90e-4a34-8f55-b15be08a18d2" />

The plots below show the average stopping distance for each of the positions along with the stopping efficiency. From these plots and those shown above it appears that as the position of the electric field is moved along the cell the more muons that are stopped. This could be because an electric field introduced earlier in the cell is able to accelerate any of the slow moving muons that would have stopped without it. And so the muons in the regime where the electric field is introduced three quarters the way along the cell are able to have more opportunity to stop before being accelerated in the last quarter of the cell.  There was a larger increase in the stopping efficiency for 0.75 position than from 0.25 to 0.5, but the difference is only two percent so may not be that significant. 

<img width="530" height="345" alt="efficiency_of_each_position" src="https://github.com/user-attachments/assets/76ba1239-cf16-41aa-bc3f-d1ae36da966d" />

<img width="498" height="346" alt="avg_stop_of_position" src="https://github.com/user-attachments/assets/4f67afd0-50ac-4582-ac34-cf237a67eb8b" />

## Run two 

This run aimed to have the electric field placed throughout the whole cell, did this by placing the electric field at cell start and length of the field map is the length of the cell. For these simulations the cell length was 500 mm. The stopping distribution for this electric field is shown below, this stopping distribution is very similar to that for an electric field placed from 0.25 of the cell. 

<img width="466" height="361" alt="whole_Cell_stopp_distr" src="https://github.com/user-attachments/assets/7cc01be9-8e52-4c04-bded-238ae4c73872" />


<img width="657" height="426" alt="electric_field_stopp" src="https://github.com/user-attachments/assets/be78a7b9-63db-4572-9bb0-a393c3cfcf4f" />

## Run three 

Ran the same simulations above for 0.25, 0.50, 0.75 and the whole cell but with radius set to 40 mm, cell length 1000 mm and pressure set to 60 mbar to see how this changed the stopping distributions. 

<img width="680" height="420" alt="electric_field_stopp_run_3" src="https://github.com/user-attachments/assets/9f13683d-eb8e-4b83-baec-1b5a9a2b58c2" />

The stopping distribution below is the same cell with no electric field applied to compare. 

<img width="494" height="346" alt="stopping_distri_no_electric_field" src="https://github.com/user-attachments/assets/e2022d47-a54c-4d06-b6bc-722be539ee6e" />

## Correct placement of electric field

The previous plots did not have the electric field where it was expected and so after testing to make sure the field was placed correctly, shown in the field tests page, produced the following stopping distributions, changing the position of the electric field within the gas cell. The second plot shows these stopping distributions compared with no electric field applied to the cell. From these distributions it is clear to the see where the electric fields begin as the stopping distribution amplitude decreases as soon as the electric field is introduced. The distributions before the electric field is introduced matches with the no electric field case as expected, showing that the impact of adding the electric field is that it reduces the number of muons stopped.

<img width="535" height="327" alt="correct_stopp_distri_e_fields" src="https://github.com/user-attachments/assets/6a726902-b750-478c-b340-5a80b5c80be3" />

<img width="522" height="327" alt="comparison_field_and_nofield" src="https://github.com/user-attachments/assets/1206df0a-f091-417d-8774-68111c7bcdeb" />
