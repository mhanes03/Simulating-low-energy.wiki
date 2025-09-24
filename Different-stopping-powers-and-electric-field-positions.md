# Different electric field positions

Wanted to see how the position of the electric field within the cell impacted the stopping distribution of the muons, sampled full cell, half, quarter and three quarters of the cell. The electric field for these simulations was 0.1 MV/m and pressure of 60 mbar and so corresponds to a stopping power of $3.46 \ MeV \ cm^2 /g$, found using the equation below. The input file used to produce these plots is shown below along with the bash script and gpl script for plotting. 

$E = S \rho \times 100$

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

# 60 mbar, converted to atm 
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
param -unset field_len=$cell_length-($position-$cell_start)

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

fieldexpr E_forward length=$field_len+$cell_start radius=$cell_radius Ez=$E_field_magnitude 

place E_forward z=$position+($field_len/2)

********************************Setting up the beam************************************

# more realistic beam
beam ASCII file=$beam_filename beamZ=-$cell_start nEvents=5000

particlecolor mu+=1,0,0

************************Setting up the tuples*****************************************

fieldntuple field file=field z=10,1010,10 format=ascii

**************************zntuple*****************************************************

zntuple zloop=$cell_start:($cell_start+$cell_length):10 format=asciiExtended

***********************beamlossntuple trace profile***********************************

beamlossntuple $He_density filename=beamloss require=(z>$cell_start&&z<$cell_start+$cell_length&&(Pz*Pz+Py*Py+Px*Px)<0.0000000001&&PDGid==-13&&(x*x+y*y<$cell_radius*$cell_radius)) format=asciiExtended

profile filename=profile.txt particle=mu+ zloop=$cell_start:($cell_start+$cell_length):10 coordinates=centerline

*****************************timentuples***********************************************

do tim 0 1000
  timentuple time_output file=time_output time=$tim format=asciiExtended referenceParticle=1
enddo 
```



</details>

<details>
<summary>vary_position.sh</summary>

```bash
# !/bin/bash

for position in $(seq 0.0 0.25 0.75)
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

gnuplot ../multiplot_elec_Stopp_distr.gpl
gnuplot ../plot_fields.gpl

```



</details>

<details>
<summary>multiplot_elec_Stopp_distr.gpl</summary>


```
# Load styles
load "~/gpls/nature.journal"
load "~/gpls/bluegold-sl.colour"

#set format y '%1.0f'
set format x '%1.0f'


################################ Muons stopped by z ############################

set term pdfcairo

# Set axis labels
set xlabel "z (mm)"
set ylabel "Counts"

set style fill solid 0.3

set output 'muons_stopped_versus_z_run_one.pdf'

set multiplot layout 2,2 columns

# plots the z stopping distance distribution
p[0:1010][0:110] '../0.0/beamloss.txt' u 3 bins=50 w boxes title 'No field', \
 '0.25/beamloss.txt' u 3 bins=50 w boxes title '0.25'

p[0:1010][0:110] '../0.0/beamloss.txt' u 3 bins=50 w boxes title 'No field', \
 '0.50/beamloss.txt' u 3 bins=50 w boxes title '0.50' 


p[0:1010][0:110] '../0.0/beamloss.txt' u 3 bins=50 w boxes title 'No field', \
 '0.75/beamloss.txt' u 3 bins=50 w boxes title '0.75'


p[0:1010][0:110] '../0.0/beamloss.txt' u 3 bins=50 w boxes title 'No field', \
 '0.00/beamloss.txt' u 3 bins=50 w boxes title 'full cell'


unset multiplot 


exit

```


</details>


<img width="522" height="327" alt="comparison_field_and_nofield" src="https://github.com/user-attachments/assets/1206df0a-f091-417d-8774-68111c7bcdeb" />


<img width="687" height="421" alt="ez_run7" src="https://github.com/user-attachments/assets/ec304dec-f6b3-4c76-a201-78789619019a" />


# Different stopping powers 

Below shows the stopping power of muons in helium, from this plotted chose stopping powers 50 and 1000 $MeV \ cm^2 / g$ and applied the corresponding electric field in an attempt to balance the stopping power and electric field. The corresponding electric found using the same equation shown above. Each simulation was run for a pressure of 60 mbar and temperature 10 K. 

<img width="1002" height="608" alt="stopping_power_he_muons" src="https://github.com/user-attachments/assets/6686cab6-68c1-414a-aa29-183b98a943e0" />

The input file and bash scripts for the following plots are shown below. 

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

# 60 mbar, converted to atm 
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
param -unset field_len=$cell_length-($position-$cell_start)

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

fieldexpr E_forward length=$field_len+$cell_start radius=$cell_radius Ez=$E_field_magnitude 

place E_forward z=$position+($field_len/2)

********************************Setting up the beam************************************

# more realistic beam
beam ASCII file=$beam_filename beamZ=-$cell_start nEvents=5000

particlecolor mu+=1,0,0

************************Setting up the tuples*****************************************

fieldntuple field file=field z=10,1010,10 format=ascii

**************************zntuple*****************************************************

zntuple zloop=$cell_start:($cell_start+$cell_length):10 format=asciiExtended

***********************beamlossntuple trace profile***********************************

beamlossntuple $He_density filename=beamloss require=(z>$cell_start&&z<$cell_start+$cell_length&&(Pz*Pz+Py*Py+Px*Px)<0.0000000001&&PDGid==-13&&(x*x+y*y<$cell_radius*$cell_radius)) format=asciiExtended

profile filename=profile.txt particle=mu+ zloop=$cell_start:($cell_start+$cell_length):10 coordinates=centerline

*****************************timentuples***********************************************

do tim 0 1000
  timentuple time_output file=time_output time=$tim format=asciiExtended referenceParticle=1
enddo 

```



</details>


<details>
<summary>sample_stp.sh</summary>

```bash

# !/bin/bash

electric_fields="0.1 1.445 28.891"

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

    for position in $(seq 0.0 0.25 0.75)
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
      apptainer run --app g4blmpi ~/g4blmpi_muoncooling_20250821.sif 16 low_energy.g4bl factor=$position E_field_magnitude=$electric > g4_out

      # move to previous directory
      cd ..

    done

    cd ..

done

# no electric field run 

electric=0.0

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

apptainer run --app g4blmpi ~/g4blmpi_muoncooling_20250821.sif 16 low_energy.g4bl E_field_magnitude=$electric > g4_out

```


</details>

## S = $3.46 \ MeV \ cm^2 /g$ E = 0.1 M V/m

<img width="522" height="327" alt="comparison_field_and_nofield" src="https://github.com/user-attachments/assets/1206df0a-f091-417d-8774-68111c7bcdeb" />

Field beginning half way along the cell as shown in the electric field plot above for the different positions.

![energy_v_time_log](https://github.com/user-attachments/assets/dc13aa03-991c-476c-bc2c-a1f41928ceb7)

Full cell

![energy_v_time_log](https://github.com/user-attachments/assets/5e29739e-cd42-4a1e-b62e-c912e1b0bd9d)


## S = $50 \ MeV \ cm^2 /g$ E = 1.445 M V/m

First looked at how the stopping distributions changed for a larger electric field

<img width="554" height="343" alt="stopping_distr_1 455" src="https://github.com/user-attachments/assets/f0bdd68b-f9c0-4179-a690-fb7a8e4f618d" />

This shows the energy versus time plot for an electric field applied from half way along the cell. 

![energy_v_time_log](https://github.com/user-attachments/assets/72ef8ab0-a73b-41d6-8aaa-366846df6ae3)

Full cell 

![energy_v_time_log](https://github.com/user-attachments/assets/755ab6d9-6536-4266-8a62-821ba6361583)



## S = $1000 \ MeV \ cm^2 /g$ E = 28.891 M V/m

<img width="702" height="436" alt="stopping_distr_28891" src="https://github.com/user-attachments/assets/70278692-83ef-4809-8c4b-4da963326adb" />


![energy_v_time_log](https://github.com/user-attachments/assets/14270e20-f45c-4fc0-b5fa-56d3067ce29a)


Full cell

![energy_v_time_log](https://github.com/user-attachments/assets/7d48d604-58c9-4cef-b856-1195ebd124a1)



