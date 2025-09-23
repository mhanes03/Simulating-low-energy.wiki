# Matching stopping powers and electric fields

The aim was to balance the electric field applied to the gas cell with the stopping power, to find the electric field that corresponds to a particular stopping power the equation below was used. Where $E$ was the electric field in $M V/m$, $\rho$ was the density of the helium in the gas cell in $g/cm^3$ and $S$ was the stopping power in $MeV cm^2/g$. For run one and two the corresponding electric field was found for stopping powers 50 and 1000 $MeV cm^2/g$, for two different gas cells.

$E = S \rho \times 100$

## Run one 
This run was done for a pressure of $60 \ mbar$, and temperature $10 \ K$ this corresponded to electrics fields : $E = 1.45 , \ 28.89 \ MV/m$ calculated using the equation above. For these simulations the electric field begins from the middle of the cell and continues to the end of the cell. The bash script used to carry this simulation is shown below as well as the input file. 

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

The stopping distributions for the two stopping powers is shown below, the main difference between the two stopping powers is that for $S = 1000 \ MeV cm^2/g$ muons are only stopped in approximately the first 280 mm. This is not was expected because the electric field should not be acting until half way through the cell and would expect it to only affect the stopping distribution closer to the middle of the cell. Similar behaviour is seen for $S = 50 \ MeV cm^2/g$ where the electric field seems to be acting earlier than the middle of the cell. 

<img width="690" height="285" alt="run_one_stopp" src="https://github.com/user-attachments/assets/84c22caa-9ef2-444e-8ad9-c5c10761232e" />

### Time distributions from beamlossntuple

The time distributions for the two stopping powers are very similar, showing that muons are either being stopped between ~ 700 ns and 950 ns. The large peak at t = 2000 ns is strange as this implies that no muons are stopped between 1000 ns and 2000 ns, the peak is also larger than the largest bar in the earlier times. 

<img width="472" height="330" alt="time_distribution_of_stopping_run_one_1 4" src="https://github.com/user-attachments/assets/a1650744-5a5e-4892-a083-2a706bb4bf74" />

<img width="477" height="330" alt="time_distribution_of_stopping_run_one_28" src="https://github.com/user-attachments/assets/0b2ea2ae-908f-41f9-8868-ec671811b9ff" />

### Time distributions from end of the cell zntuple z = 1010 mm

The time distributions show what times the muons arrive at the end of the cell, this is a similar time range to that seen in the bunch in the beamloss data distribution above, there are however no muons around at the end of the cell after approximately 900 ns. 

<img width="533" height="385" alt="time_distrib_run_one_1 4_z_1010" src="https://github.com/user-attachments/assets/68c3b08e-33b3-44d7-8177-e33264dd35df" />

<img width="585" height="377" alt="time_distrib_run_one_28_z_1010" src="https://github.com/user-attachments/assets/6de84385-f018-47eb-ab4a-f11b17965aa7" />

## Run two 
This run was done for a pressure of $50 \ mbar$, and temperature $10 \ K$ this corresponded to electrics fields : $E = 1.20 , \ 24.08 \ MV/m$ calculated using the equation shown above. Like done in run one the electric field begins from the middle of the cell and continues until the end. The bash script used for this simulation is shown below with the input file too. 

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

The stopping distributions for the stopping powers are shown below, these distributions are very similar to those seen in run one which is expected as the only change is the pressure, which was only a $10 \ mbar$ difference. These simulations also suggest that the electric field is acting before the middle of the cell. To check this will plot the electric field in the simulations. 

<img width="689" height="300" alt="run_two_stopp" src="https://github.com/user-attachments/assets/b994ba92-188b-4722-b556-f4cce6cc5ac4" />

### Time distributions from beamloss 

<img width="648" height="458" alt="time_distribution_of_stopping_run_two_1 2" src="https://github.com/user-attachments/assets/89ffaba8-f63c-417e-8f3f-988d73c3fa8b" />

<img width="645" height="451" alt="time_distribution_of_stopping_run_two_24" src="https://github.com/user-attachments/assets/243a2e8b-81e8-4ddf-8d62-7c7a2fe922ee" />

## Electric field 

By introducing a fieldntuple was able to plot the Ez versus z to check when the electric field was being implemented in the cell. To check this ran an earlier input file that didn't use muCool so that the simulation would run quicker, the way the field was implemented was the same. As shown below the field was not being added to the gas cell correctly. This was solved in field tests page and was due to placing the volume of the field incorrectly.  

<img width="687" height="421" alt="ez_z_original_positions" src="https://github.com/user-attachments/assets/b60fbb52-cba0-439b-9f44-1dd5fad9a900" />

After fixing the field the placement was confirmed and produced the following plots, confirming the field was starting where expected. And so run one and two above were repeated with the field placed correctly. 

<img width="687" height="421" alt="ez_run7" src="https://github.com/user-attachments/assets/ec304dec-f6b3-4c76-a201-78789619019a" />


## Run one repeated with fixed electric field 

This run was for a pressure of 60 mbar, cell length 1000 mm and radius 40 mm, first the stopping distributions are shown for the two stopping powers sampled $50$ and $1000 \ MeV \ cm^2/g$. The input file run for these is shown below, with the corrected electric field.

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

place E_forward z=$position+$field_len/2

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

### Stopping distributions 

From the stopping distributions shown below as soon as the electric field is turned on at ~510 mm the stopping distributions change drastically. For $S = 1000 \ MeV \ cm^2/g$ the distribution ends and it appears that no more muons are stopped after this point. Whereas for the lower stopping power $S = 50 \ MeV \ cm^2/g$ there still are muons at later times but there much fewer being stopped.

<img width="682" height="262" alt="run_one_stopp_correct" src="https://github.com/user-attachments/assets/d3348b89-2373-481a-88a9-4bb3cd8e0c8d" />

### $S = 50 \ MeV \ cm^2 / g$ 
Below are the time distributions, first is the time distributions as a function of z, obtained from the zntuples and next is the time distribution from the beamlossntuple. Therefore, the time distribution from the beamlossntuple shows the time distribution of muons stopping. 

### Time distribution from the zntuples

The gifs produced for the different stopping powers was produced using the gpl script shown below. 

<details>
<summary>time_distributions.gpl</summary>


```
# Load styles
load "~/nature.journal"
load "~/gpls/bluegold-sl.colour"

set format y '%1.0f'
set format x '%1.0f'

cd 'zntuples' 

start = 10
end = 1010
step = 10

########################################### Gifs ######################################
set term gif animate delay 50 loop 0 

set output 'time_distributions.gif'

set style fill solid 0.5

# Set axis labels
set xlabel "Time (ns)"
set ylabel "Events"

# using autoscale
files(n) = sprintf('Z%d.txt', n)
do for [i=start:end:step] {p[650:950][0:200] files(i) u 7 bins=50 w boxes title sprintf('z = %d mm', i)}
```



</details>

The gif below show the time distribution as a function of z, this shows a similar distribution that decreases as z increases along the length of the cell. Only at z = 140 mm is there a change where the distribution changes, this frame is shown separately below. In this frame the left distribution is very similar to the other z positions expect a greater height is seen. But on the right there is a much later time bar shown at approximately 1500 ns which doesn't appear in any other z slice, it is not clear why this is there. The amplitude for this z = 140 mm slice is much larger at approximately 450 opposed to approximately 200 for the rest, suspect this is because of how the data is binned because each frame has 50 bins and this frame has a larger area to have the same bins, and so the height and width will be greater.

![time_distributions](https://github.com/user-attachments/assets/4f8d78b1-346d-4283-8146-7dbde968be40)

<img width="413" height="285" alt="s_50_run_one_z_140" src="https://github.com/user-attachments/assets/2b77820a-420a-43f9-b9cc-ecad88336339" />

### Time distribution from beamloss 

The beamloss time distribution below shows the time distribution of the stopped muons, the distribution on the left of the plot has a similar shape to that seen in the time distributions as a function of z, but there is a large peak at approximately 2000 ns. This peak is larger than the the bars in the rest of the plot still not sure what this peak represents, it could relate to the peak seen in the z = 140 mm frame shown above.

<img width="400" height="268" alt="beamloss_time_distri_50" src="https://github.com/user-attachments/assets/41d573ad-2f18-4b4e-9792-e237ee0df421" />

### $S = 1000 \ MeV \ cm^2 / g$ 

### Time distributions from zntuples 

Like before the gif before shows the time distribution as a function of z, the distribution height decreases as z increases, and has a slight widening of the distribution. But unlike the lower stopping power there is no frame where the distribution changes drastically, and the z = 140 mm frame is shown below and does not resemble that seen above. 

![time_distributions](https://github.com/user-attachments/assets/a021b0a6-986d-4e7f-8129-8430ca1b5f20)

<img width="504" height="354" alt="time_distrib_run_one_140_1000" src="https://github.com/user-attachments/assets/ce56062b-1ee2-458f-a40c-454a408a828a" />

### Time distribution from beamloss 
Below shows the time distribution of the stopped muons within the dimensions of the gas cell, this distribution is very similar to $S = 50 \ MeV \ cm^2/g$ with a peak at approximately 2000 ns. However, unlike $S = 50 \ MeV \ cm^2/g$ there are no muons in any of the time distributions as a function of z at times later than 950 ns, and so unsure how muons could be stopping at approximately 2000 ns in the cell and not be in one of the zntuples. 


<img width="387" height="267" alt="beamloss_time_distri_1000" src="https://github.com/user-attachments/assets/360736a8-b09e-4088-be4a-759d62cf32d6" />

## Peak at t = 2000 ns

To investigate why there is a peak at t = 2000 ns for the beamloss time distribution decided to plot z versus t from the beamloss file to see if this can show where these muons are in the gas cell at this time. Below show the z versus t for both of the stopping powers, 50 and 1000 $MeV \ cm^2/g$, these show that there appears to be a muon for all the z positions up to approximately 500 mm. When looking through the input file saw that there was a reference particle command, and so thought these muons may be reference muons, and so may disappear from the beamlossntuple when this is removed, as the manual states that they are tracked in the beamlossntuple and they are not tracked in zntuples. 

<img width="490" height="339" alt="z_v_t_run_one_50" src="https://github.com/user-attachments/assets/02368a9a-63bc-44d8-a2c1-9dbb5de70c65" />


<img width="473" height="335" alt="run_one_z_v_t_1000" src="https://github.com/user-attachments/assets/1445106b-9112-49ed-a1b7-169a9e6d7dbc" />

## Run three 

Ran the input file without the reference particle to see if this removed the peak at t = 2000 ns, when plotting z versus t and time distributions both still show a peak at t = 2000 ns. This suggests that the reference particle isn't responsible for the peak, or that it wasn't removed properly. Used the input file shown below, didn't produce timentuples, traces or profiles to make the simulation run quicker the needed tuples were the beamloss and zntuples. 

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

```



</details>

### S = 50 $MeV \ cm^2/g$

<img width="627" height="419" alt="tun_three_50" src="https://github.com/user-attachments/assets/670e8904-97df-46e4-a118-7b21d20affa9" />

<img width="620" height="423" alt="time_dist_beamloss_50" src="https://github.com/user-attachments/assets/2401943f-a4d2-41f8-a981-e9d452829d95" />


### S = 1000 $MeV \ cm^2/g$

<img width="607" height="427" alt="run_three_1000" src="https://github.com/user-attachments/assets/b7cb01f8-4ba3-4b88-a05e-1cc62abed4cc" />

<img width="626" height="433" alt="run_three_1000_beamloos_time" src="https://github.com/user-attachments/assets/1b95df30-994e-47bb-b2f7-8649e946c15d" />


