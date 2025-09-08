# Optimising the cell 
To optimise the cell first the degrader material and thickness were chosen, then the cell radius was altered and as the cell length was altered the density of helium was taken into consideration. The magnitude of the magnetic field was also considered while changing the cell radius. The input file run for these simulations is shown below in high_energy.g4bl. 

<details>
<summary>high_energy.g4bl</summary>

```
* produces a He-4 gas cell, with a degrader of chosen width and material 
* using a BLtrack file for the beam and has a simple solenoidal field
*
* creates a zntuple, timentuple, profile ntuple, and a beamlossntuple 

physics QGSP_BERT disable=Decay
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

********************************Setting up the beam************************************

# more realistic beam
beam ASCII file=$beam_filename beamZ=-$cell_start nEvents=5000

particlecolor mu+=1,0,0

************************Setting up the tuples*****************************************

**************************zntuple*****************************************************

# creates the zntuple files 
zntuple zloop=$cell_start:($cell_start+$cell_length):10 format=asciiExtended

***********************beamlossntuple trace profile***********************************

beamlossntuple $He_density filename=beamloss require=(z>$cell_start&&z<$cell_start+$cell_length&&(Pz*Pz+Py*Py+Px*Px)<0.0000000001&&PDGid==-13&&(x*x+y*y<$cell_radius*$cell_radius)) format=asciiExtended

# creates a for009.dat file for ecalc9 if wanted otherwise makes an ascii file 
if $for_file
 trace nTrace=1000 oneNTuple=1 require=(PDGid==-13) format=for009.dat
else
 trace nTrace=1000 oneNTuple=1 require=(PDGid==-13) format=asciiExtended
endif 

# profile tuple can be used to plot emittance 
profile filename=profile.txt particle=mu+ zloop=$cell_start:($cell_start+$cell_length):10 coordinates=centerline

*****************************timentuples***********************************************

# loops over time 0 to 1000 to create timentuple
do tim 0 1000
  timentuple time_output file=time_output time=$tim format=asciiExtended referenceParticle=1
enddo 

```
</details>


# Choosing degrader material and thickness 

The materials chosen to sample were mylar, silver, and graphite. The thickness of the degraders were sampled between 0.01 mm and 1 mm in steps of 0.01 mm by utilising the bash script sample_thickness.sh : 
<details>
<summary>sample_thickness.sh</summary>

```
# !/bin/sh
# this bash script samples the thickness of the degrader between 0.01 mm and 1 mmm in
# steps of 0.01 mm

for thickness in $(seq 0.01 0.01 1)
do 
    # makes directory for thickness
    mkdir $thickness

    # coping the input file into the directory corresponds to thickness being run
    cp -r ./high_energy.g4bl ../BEAM_100K.txt ./$thickness

    # moves into the directory for thickness being sampled
    cd $thickness

    # prints the current working directory
    pwd 

    # prints which thickness the simulation is being run with 
    echo "Running simulation for thickness = "$thickness 'mm'

    # runs simulation in the correct thickness directory
    g4bl high_energy.g4bl degrader_thickness=$thickness > g4_out.txt

    mkdir zntuples
    mv Z* ./zntuples

    # move to previous directory
    cd ..

done 
```
</details>

To analyse the data files created from running the above bash script the momentum and z distribution were initially plotted for each of the thickness values, 


<details>
<summary>momentum_v_z.gpl</summary>


```
# Load styles
load "./nature.journal"
load "./bluegold-sl.colour"

set format y '%1.0f'
set format x '%1.0f'

cd 'zntuples' 

################################ Each of the z binned ##############################

set term pdfcairo
set autoscale
set key top left

# Set axis labels
set xlabel "|P| (MeV/c)"
set ylabel "Counts"
set style fill solid 0.5 

# using autoscale
files(n) = sprintf('Z%d.txt', n)
do for [i=10:510:10] {set output sprintf('%d.pdf', i) 
p files(i) u (sqrt(($4)**2+($5)**2+($6)**2)) bins=25 w boxes title sprintf('z = %d mm', i)}

######################################### Gif ##########################################

set term gif animate delay 50 loop 0 

set output 'momentum_distr.gif'
set style fill solid 0.5 

set xlabel "|P| (MeV/c)"
set ylabel 'Counts'

# using autoscale
files(n) = sprintf('Z%d.txt', n)

#do for [i=10:510:10] {p files(i) u (sqrt(($4)**2+($5)**2+($6)**2)) bins=25 w boxes title sprintf('z = %d', i)}

# with scales defined 
do for [i=10:510:10] {p[0:32.5][0:120] files(i) u (sqrt(($4)**2+($5)**2+($6)**2)) bins=25 w boxes title sprintf('z = %d mm', i)}

cd '..'

############################ Mean momentum versus z ####################################

set term pdfcairo
set autoscale

set xlabel 'z (mm)'
set ylabel '|P_{avg}| (MeV/c)'

set output 'mean_momentum_v_z_lines.pdf'
p 'P_mean_versus_z.txt' u 1:2 w l notitle 

exit
```
</details>

The figures below show the stopping efficiency versus the degrader thickness for each of the degrader materials, each of the materials show a distribution of efficiency over specific degrader thickness values. The peak efficiency values are similar for each being approximately 0.8, the main difference is the width of the distribution. Mylar has the largest distribution, this suggests there are more values of degrader thickness for mylar that stops the muons within the cell than graphite and silver.

<img width="890" height="440" alt="stopping_efficiency_v_thickness" src="https://github.com/user-attachments/assets/980f87c5-6247-4c5f-bba1-b418fee21b72" />


<img width="1005" height="449" alt="avg_stopping_dist_v_thickness" src="https://github.com/user-attachments/assets/a9e18caf-3b82-47db-9adf-d04f4b68d1dd" />

### Graphite
![z_stop_new (2)](https://github.com/user-attachments/assets/5f4cb0a9-dbc5-45e3-8ba3-aed98c76a2b2)

### Mylar
![z_stop_new (3)](https://github.com/user-attachments/assets/c31b0d86-246d-43fd-b981-86c6113097ce)

### Silver
![z_stop (3)](https://github.com/user-attachments/assets/fbc02379-5e30-47eb-b553-6fbf376fcbbd)

# Choosing cell dimensions 
## Cell radius 
## Cell length
```