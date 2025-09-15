# Introducing low energy 
https://github.com/mhanes03/Simulating-low-energy/tree/main/intro_low_energy 

Using the optimised cell in previous page the muCool physics list was added to the input file and the simulation was run with the optimised parameters. The momentum and stopping distributions were plotted to see the impact of adding the low energy physics, the stopping efficiency and average stopping distance were calculated using the python script shown below, stopping_efficiency.py. The analysis was done using the bash script, analysis.sh, to produce the plots and run the python scripts. The relevant gpl scripts used in gnuplot are shown below.

<details>
<summary>input.g4bl</summary>


```
* produces a He-4 gas cell, with a degrader of chosen width and material 
* using a BLtrack file for the beam and has a simple solenoidal field
*
* creates a zntuple, timentuple, profile ntuple, and a beamlossntuple 

physics muCool list=0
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

*****************************Electric field********************************************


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

<details>
<summary>stopping_efficiency.py</summary>


```python
# extracts all the parameters from the beamlossntuple
# calculates the stopping efficiency of the muons by finding length 
# of the z array that is extracted from the beamlossntuple and dividing by number of muons

import numpy as np 

# reads in the thickness
initial_muons = 5000

x,y,z,Px,Py,Pz,t,PDGid,EventID,TrackID,ParentID,Weight,Bx,By,Bz,Ex,Ey,Ez,ProperTime,PathLength,PolX,PolY,PolZ,InitX,InitY,InitZ,InitT,InitKE= np.loadtxt('beamloss.txt', skiprows = 2, unpack=True)

# finds the length of z array and this number of stopped muons 
stopped_muons = len(z)
efficiency = stopped_muons/initial_muons
z_avg = np.mean(z)

# prints to screen so that can be written to file
print('Average stopping distance :', z_avg)
print('Stopping efficiency :', efficiency)
```


</details>

<details>
<summary>analysis.sh</summary>


```bash
# !/bin/sh

#mkdir zntuples
mkdir analysis

#mv Z* ./zntuples

echo 'plotting momentum plots'

gnuplot ~/gpls/momentum_v_z.gpl

mv ./zntuples/*.pdf ./analysis
mv ./zntuples/*gif ./analysis

echo 'plotting z stopping distribution'

gnuplot ~/gpls/stopping_distr.gpl

mv *.pdf ./analysis

echo 'calculating stopping efficiency and average stopping distance'

python3 ../../stopp_efficiency.py > stop_eff_values.txt
```



</details>


<details>
<summary>momentum_v_z.gpl</summary>


```
# Load styles
load "~/nature.journal"
load "~/bluegold-sl.colour"

set format y '%1.0f'
set format x '%1.0f'

cd 'zntuples' 

start = 10
end = 200
step = 10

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
do for [i=start:end:step] {set output sprintf('%d.pdf', i) 
p files(i) u (sqrt(($4)**2+($5)**2+($6)**2)) bins=25 w boxes title sprintf('z = %d mm', i)}

######################################### Gif ##########################################

set term gif animate delay 50 loop 0 

set output 'momentum_distr.gif'
set style fill solid 0.5 

set xlabel "|P| (MeV/c)"
set ylabel 'Counts'

# using autoscale
files(n) = sprintf('Z%d.txt', n)

#do for [i=start:end:step] {p files(i) u (sqrt(($4)**2+($5)**2+($6)**2)) bins=25 w boxes title sprintf('z = %d', i)}

# with scales defined 
do for [i=start:end:step] {p[0:32.5][0:120] files(i) u (sqrt(($4)**2+($5)**2+($6)**2)) bins=25 w boxes title sprintf('z = %d mm', i)}

cd '..'

############################ Mean momentum versus z ####################################

set term pdfcairo
set autoscale

set xlabel 'z (mm)'
set ylabel '|P_{avg}| (MeV/c)'

#set output 'mean_momentum_v_z_lines.pdf'
#p 'P_mean_versus_z.txt' u 1:2 w l notitle 

exit
```



</details>

<details>
<summary>stopping_distr.gpl</summary>

```
# Load styles
load "~/gpls/nature.journal"
load "~/gpls/bluegold-sl.colour"

set format y '%1.0f'
set format x '%1.0f'

################################ Muons stopped by z ############################

set term pdfcairo
set autoscale 

# Set axis labels
set xlabel "z (mm)"
set ylabel "Counts"

set style fill solid 0.5

set output 'muons_stopped_versus_z.pdf'

# plots the z stopping distance distribution
p 'beamloss.txt' u 3 bins=50 w boxes notitle

exit
```



</details>

## Run one 
The stopping efficiency values shown in stopp_eff_val.txt were lower than expected, this may be because comparing to the stopping efficiency values calculated when the density was higher when choosing a thickness value for the degrader. But to check that it wasn't due to decay being turned off run two turned decay on to see how it affected the values. The stopping distribution shown in muons stopped versus z pdf was also not what was expected as the distribution was not closer to the start of the cell or end. The average stopping distance though is close to the middle of the cell as the length of the cell was 500 mm which is beneficial if want to have electric field in the middle of the cell. 

* Stopping efficiency = 0.269
* Average stopping distance = 243.48 mm

[muons_stopped_versus_z.pdf](https://github.com/user-attachments/files/22232168/muons_stopped_versus_z.pdf)

[stopp_eff_val.txt](https://github.com/user-attachments/files/22232197/stopp_eff_val.txt)

## Run two 
With decay turned on it made very little difference to the values calculated and the distributions plotted. The values calculated as shown below were very similar. The stopping distance distribution was mostly unaffected. 

* Stopping efficiency = 0.2568
* Average stopping distance = 238.28 mm

[muons_stopped_versus_z.pdf](https://github.com/user-attachments/files/22232315/muons_stopped_versus_z.pdf)

[stop_eff_values.txt](https://github.com/user-attachments/files/22232314/stop_eff_values.txt)

## Run three 
The runs with muCool were much slower than with normal physics list and so to see if it was the density value that was impacting the values ran the simulation without muCool and decay turned off to see how this changed the values. This did change the values, and so suggests that the introduction of muCool decreases the stopping efficiency which may be what is expected because it does not kill low energy muons as freely as standard physic list. 

* Stopping efficiency = 0.3844
* Average stopping distance = 245.70 mm 

[muons_stopped_versus_z.pdf](https://github.com/user-attachments/files/22232368/muons_stopped_versus_z.pdf)

[stop_eff_values.txt](https://github.com/user-attachments/files/22232367/stop_eff_values.txt)

## Run four 
This was the same as run three but with decay turned on because wanted to see how this impacted the values and if it changes values drastically. But the values are very similar and so suggests it makes very little difference to the stopping efficiency values 

* Stopping efficiency = 0.3836
* Average stopping distance = 242.84 mm 

[muons_stopped_versus_z.pdf](https://github.com/user-attachments/files/22232434/muons_stopped_versus_z.pdf)

[stop_eff_values.txt](https://github.com/user-attachments/files/22232442/stop_eff_values.txt)

The runs show that the stopping efficiency  does change because of the low energy physics added, with the efficiency decreasing by approximately 10 %. The average stopping distance though remains quite close for all the runs with the largest deviation being run two being less than 240 mm, but the rest are between 240 and 246 mm. This could be because the stopping efficiency with the standard physics list would have included muons that were killed due to their energy being too low. This then suggests that it is because the density is smaller than when the thickness was being varied. 

## Run five 
Ran the simulation with pressures 20, 40, 60 and 80 mbar to see how this changed the stopping efficiency and the average stopping distance. This was done because wanted to check had the optimal density for the cell length as this wasn't done properly in the optimising the cell page earlier. From the values below the stopping efficiency seemed to increase as the pressure increased. This was expected because as the pressure increased so did the density of the helium, which would increase the number of collisions the muons would be having and therefore they would lose more energy. The average stopping distance decreased gradually suggesting it has an impact on where the muons stop in the cell, this could also be due to the number of collisions increasing as the density increased. This behaviour is summarised in the plots at the bottom, with the stopping efficiency increasing with pressure and average stopping distance decreasing. 

<details>
<summary>press_sample.sh</summary>

```bash
# !/bin/sh

for pressure in $(seq 20 20 80)
do 
    # makes directory for pressure
    mkdir $pressure

    # coping the input file into the directory corresponds to thickness being run
    cp -r ./high_energy.g4bl ../BEAM_100K.txt ./$pressure

    # moves into the directory for thickness being sampled
    cd $pressure

    # prints the current working directory
    pwd 

    # prints which thickness the simulation is being run with 
    echo "Running simulation for pressure = "$pressure 'mbar'

    # runs simulation in the correct thickness directory
    g4bl high_energy.g4bl Pressure=$pressure/1013 > g4_out.txt

    mkdir zntuples
    mv Z* ./zntuples

    # move to previous directory
    cd ..

done 
```


</details>

### Pressure = 20 mbar 

* Stopping efficiency = 0.1728
* Average stopping distance = 251.82 mm 

[stop_eff_values.txt](https://github.com/user-attachments/files/22277382/stop_eff_values.txt)

[muons_stopped_versus_z.pdf](https://github.com/user-attachments/files/22277529/muons_stopped_versus_z.pdf)

### Pressure = 40 mbar 

* Stopping efficiency = 0.3218
* Average stopping distance = 248.57 mm

[stop_eff_values.txt](https://github.com/user-attachments/files/22277697/stop_eff_values.txt)

[muons_stopped_versus_z.pdf](https://github.com/user-attachments/files/22277711/muons_stopped_versus_z.pdf)

### Pressure = 60 mbar 

* Stopping efficiency = 0.4376
* Average stopping distance = 236.89 mm

[stop_eff_values.txt](https://github.com/user-attachments/files/22277725/stop_eff_values.txt)

[muons_stopped_versus_z.pdf](https://github.com/user-attachments/files/22277729/muons_stopped_versus_z.pdf)

### Pressure = 80 mbar 

* Stopping efficiency = 0.5128
* Average stopping distance = 218.19 mm

[stop_eff_values.txt](https://github.com/user-attachments/files/22277746/stop_eff_values.txt)

[muons_stopped_versus_z.pdf](https://github.com/user-attachments/files/22277749/muons_stopped_versus_z.pdf)

<img width="800" height="518" alt="test_five_stopp_eff_v_press" src="https://github.com/user-attachments/assets/8642fc92-b95d-4932-90b9-7a55c1be70c2" />

<img width="753" height="500" alt="test_five_avg_stopp_v_press" src="https://github.com/user-attachments/assets/849eaa28-e856-45d5-ad23-e3250f063222" />


## Run six 
This run was the same as run five except decay was turned off, the values decreased very slightly as the beamlossntuple no longer held the muons which had decayed. The plots summarising the values, were also the same suggesting having decay switched on has very little effect on the stopping efficiency and average stopping distance values. 

### Pressure = 20 mbar 

* Stopping efficiency = 0.1702
* Average stopping distance = 260.56 mm 

[stop_eff_values.txt](https://github.com/user-attachments/files/22277897/stop_eff_values.txt)

[muons_stopped_versus_z.pdf](https://github.com/user-attachments/files/22277906/muons_stopped_versus_z.pdf)

### Pressure = 40 mbar 

* Stopping efficiency = 0.3188
* Average stopping distance = 249.50 mm

[stop_eff_values.txt](https://github.com/user-attachments/files/22277919/stop_eff_values.txt)

[muons_stopped_versus_z.pdf](https://github.com/user-attachments/files/22277920/muons_stopped_versus_z.pdf)

### Pressure = 60 mbar 

* Stopping efficiency = 0.4354
* Average stopping distance = 236.59 mm

[stop_eff_values.txt](https://github.com/user-attachments/files/22277950/stop_eff_values.txt)

[muons_stopped_versus_z.pdf](https://github.com/user-attachments/files/22277953/muons_stopped_versus_z.pdf)

### Pressure = 80 mbar 

* Stopping efficiency = 0.5154
* Average stopping distance = 221.10 mm

[stop_eff_values.txt](https://github.com/user-attachments/files/22277986/stop_eff_values.txt)

[muons_stopped_versus_z.pdf](https://github.com/user-attachments/files/22277987/muons_stopped_versus_z.pdf)

<img width="728" height="497" alt="run_six_stopp_eff_v_press" src="https://github.com/user-attachments/assets/dcec5938-7d99-41fa-b78b-d4c2cba16c0a" />

<img width="770" height="489" alt="run_six_avg_stop_v_press" src="https://github.com/user-attachments/assets/95066ec6-54bf-489e-9543-a45ee46ee059" />

## Runs seven - ten 
Runs seven to ten had each of the pressures 20, 40, 60 and 80 mbar and varied the cell length between 200 and 1000 mm in steps of 100 mm to produce the plots shown below. The stopping efficiency versus cell length shows that as cell length was increased for each pressure the stopping efficiency increased. This could be because longer cells mean that the muons have longer to interact with the helium and therefore more can be stopped. For pressures 60 and 80 mbar the stopping efficiency appears to stay constant after large cell lengths, for 60 mbar it happens after 900 mm and for 80 mbar it happens sooner at approximately 700 mm. The stopping efficiency increases at a greater rate as the pressure of the gas is increased, this could be related to the number of collisions of the muons. The average stopping distance plot shows the average stopping distance of each pressure divided by the length of the cell to show how where in relation to the cell length the muons stop as the length was increased for each pressure. For lengths lower than 500 mm the average stopping distance values for all the pressures seem similar to one another, then as the length increases the higher pressure lines begin to have the muons stopping earlier in the cell. 

<img width="542" height="367" alt="pressures_length_efficiency" src="https://github.com/user-attachments/assets/ead91fc7-a224-4bb8-83e5-049c3978fc30" />

<img width="506" height="345" alt="pressure_avg_stop" src="https://github.com/user-attachments/assets/49682d08-fa35-4449-b878-6b1e8b9db53b" />

## More pressures 

<img width="504" height="360" alt="pressures_avg_stop_more_sampled" src="https://github.com/user-attachments/assets/3553d0a0-f794-4116-9e2c-e7b8e4bf4189" />

<img width="502" height="340" alt="stopping_Eff_pressure_length" src="https://github.com/user-attachments/assets/e41c77fc-a2a1-423e-a11b-4a9af5cb337d" />

