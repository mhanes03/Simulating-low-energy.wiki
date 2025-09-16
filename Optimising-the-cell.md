# Optimising the cell 
https://github.com/mhanes03/Simulating-low-energy/tree/main/optimising_cell

To optimise the cell first the degrader material and thickness were chosen, then the cell radius was altered and as the cell length was altered the density of helium was taken into consideration. The magnitude of the magnetic field was also considered while changing the cell radius. The input file run for these simulations is shown below in high_energy.g4bl. 

These simulations were run with a much higher density than the other pages, with the density being 0.001 g/cm^3

<details>
<summary>high_energy.g4bl</summary>

```
* produces a He-4 gas cell, with a degrader of chosen width and material 
* using a Gaussian beam and high energy

physics QGSP_BERT 
trackcuts keep=mu+ maxTime=1e+9

# trace the first 10 tracks
trace nTrace=1000 oneNTuple=1 require=(PDGid==-13)

************************************Gas cell*******************************************
* cell dimensions in mm defined, and He-4 gas parameters defined

# how far from the start of the world the gas cell will begin
param cell_start=10.0

# length and radius dimensions
param -unset cell_length=500.0
param -unset cell_radius=20.0

# Gas constant cm3*atm/K/mol
param R=82.056

# mass and temperature of He-4
param MHe=4.002602
param He_temp=10

# density
param He_density=0.001

#He_density=$MHe*$Pre/$R/$He_temp

# mbar
param -unset Pressure=50 
param Pre=($R*$He_temp*$He_density)/$MHe

# define He-4 gas at some density and temperature
material He Z=2 A=$MHe state=g density=$He_density temperature=$He_temp pressure=$Pre

# creating the gas cell and placing the cell
tubs gas_cell outerRadius=$cell_radius length=$cell_length material=He color=0,1,0
place gas_cell z=$cell_start+($cell_length/2) 

*******************************Degrader parameters**************************************
* degrader thickness in mm

# in mm
param -unset degrader_thickness=0.88

# in K
param degrader_temp=298

# defining the degrader and placing the degrader
tubs degrader outerRadius=$cell_radius length=$degrader_thickness material=MYLAR color=1,0,0 
place degrader z=0.9*$cell_start

*****************************Fields****************************************************

*****************************Magnetic field********************************************

# defines the solenoidal field parameters, small offset used so that particle trakcs that 
# die on the solenoid are not included in the beamlossntuple
param sol_inner_R=$cell_radius+0.1 
param sol_outer_R=$sol_inner_R+2

coil default material=Cu 

solenoid default alternate=1 color=0,1,0 kill=1

coil Focus1 innerRadius=$sol_inner_R outerRadius=$sol_outer_R length=$cell_length*2

# need a coil and current, coil defined above as Focus1
solenoid USFocus coilName=Focus1 current=1990 

# field lines shown in visualisation
fieldlines exit=1 center=0,0,$cell_start nLines=100

# adds the solenoid to the world
place USFocus z=($cell_length/2)+$cell_start

********************************Setting up the beam**************************************

# more realistic beam
beam ASCII file=BEAM_100K.txt beamZ=-$cell_start nEvents=5000

particlecolor mu+=1,0,0

************************Setting up the tuples*****************************************

# zntuple to sample along the gas cell 

#zntuple zloop=$cell_start:($cell_start+$cell_length):($cell_length*0.25) format=asciiExtended

zntuple zloop=$cell_start:($cell_start+$cell_length):10 format=asciiExtended

# keeps track of the positive muons that are within the gas cell that have stopped 
beamlossntuple $He_density require=(z>$cell_start&&z<$cell_start+$cell_length&&(Pz*Pz+Py*Py+Px*Px)<0.0000000001&&PDGid==-13&&(x*x+y*y<$cell_radius*$cell_radius)) format=asciiExtended

param -unset time_val=0.1

timentuple $cell_length time=$time_val format=asciiExtended

```
</details>


# Choosing degrader material and thickness 

## Method

The materials chosen to sample were mylar, silver, and graphite. The thickness of the degraders were sampled between 0.01 mm and 1 mm in steps of 0.01 mm by utilising the bash script sample_thickness.sh : 
<details>
<summary>sample_thickness.sh</summary>

```bash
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

### Momentum distributions
To analyse the data files created from running the above bash script the momentum distribution was plotted as a function of the z position using the momentum_v_z.gpl script shown below. This script also produced a gif of the momentum distributions to show all the z plots for each thickness, and it produced the plot of average momentum versus z, with the average momentum calculated using the python script find_mean_step.py shown below.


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

<details>
<summary>find_mean_step.py</summary>


```python
# extracts all the parameters from the zntuple 
# calculates the mean value of magnitude of the momentum and writes them to a text file 
# for plotting 

import numpy as np 

# parameters of the cell ran by simulation 
cell_length = 500
cell_start = 10
step = 0.1
N = 100 

# opens new file for data to be written to 
open('P_mean_versus_z.txt', 'x')

# loops over each of the zntuples files and extracts the momentum and finds the mean
for i in range (0, 51, 1):
  file = 'Z' + str(int(cell_start + 10*i)) + '.txt'
  x,y,z,Px,Py,Pz,t,PDGid,EventID,TrackID,ParentID,Weight,Bx,By,Bz,Ex,Ey,Ez,ProperTime,PathLength,PolX,PolY,PolZ,InitX,InitY,InitZ,InitT,InitKE= np.loadtxt(file, skiprows = 2, unpack=True)
  
  # finds the mean and the average value 
  P = np.sqrt(Px**2 + Py**2 + Pz**2)
  P_mean = np.mean(P)
  z = np.mean(z)

  # writes the values to file
  with open('P_mean_versus_z.txt', 'a') as f:
  	f.write(str(z) + ' ' + str(P_mean)+'\n')


f.close()
```

</details>

### Stopping distributions
To evaluate the degraders better the stopping distributions were plotted, these shown where in the cell on average the muons stopped and how many of them were stopped, shown by the stopping efficiency. The stopping_distr.gpl script plots the z stopping distribution for each of the thickness values, using the data from the beamlossntuple which is produced by G4beamline and keeps track of the all the stopped muons and records where they stop. The z_stop_gif.gpl uses all the z stopping distribution plots for each thickness and creates a gif to easily show how they change for each thickness. Whereas stopping_analysis.gpl plots the stopping efficiency for each thickness by using the calculated efficiency from stopping_efficiency.py with the bash script find_efficiency running both of these scripts to produce the plot. 

<details>
<summary>stopping_distr.gpl</summary>

```
# Load styles
load "./nature.journal"
load "./bluegold-sl.colour"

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

<details>
<summary>z_stop_gif.gpl</summary>


```
# Load styles
load "./nature.journal"
load "./bluegold-sl.colour"

set format '%.0f'

set term gif animate delay 50 loop 0 
set autoscale

set output 'z_stop.gif'
set style fill solid 0.5 

# Set axis labels
set xlabel "z (mm)"
set ylabel "Counts"

# using autoscale
n = 0.29
path(n) = sprintf('%.2f', n)

do for [i=29:100] {cd path(n)
p[0:515][0:200] 'beamloss.txt' u 3 bins=50 w boxes title sprintf('thickness = %.2f mm' , i*0.01)
n = n+0.01
cd '..'}

exit
```

</details>


<details>
<summary>stopping_analysis.gpl</summary>


```
# Load styles
load "./nature.journal"
load "./bluegold-sl.colour"

set term pdfcairo
set autoscale 

# Set axis labels
set xlabel "Degrader thickness (mm)"
set ylabel "Stopping efficiency of muons"

set output 'stopping_efficiency.pdf'

# plots the z stopping distance distribution
p[0:1][0:1] 'efficiency.txt' u 1:2 w l notitle

exit
```

</details>


<details>
<summary>stopping_efficiency.py</summary>


```python
# extracts all the parameters from the zntuple 
# calculates the mean value of magnitude of the momentum and writes them to a text file 
# for plotting 

import numpy as np 

initial_muons = 5000

x,y,z,Px,Py,Pz,t,PDGid,EventID,TrackID,ParentID,Weight,Bx,By,Bz,Ex,Ey,Ez,ProperTime,PathLength,PolX,PolY,PolZ,InitX,InitY,InitZ,InitT,InitKE= np.loadtxt('beamloss.txt', skiprows = 2, unpack=True)

stopped_muons = len(z)
efficiency = stopped_muons/initial_muons

print(efficiency)
```

</details>

<details>
<summary>avg_stopp.py</summary>


```python
# extracts all the parameters from the zntuple 
# calculates the mean value of magnitude of the momentum and writes them to a text file 
# for plotting 

import numpy as np 

initial_muons = 5000
thickness = change_this

x,y,z,Px,Py,Pz,t,PDGid,EventID,TrackID,ParentID,Weight,Bx,By,Bz,Ex,Ey,Ez,ProperTime,PathLength,PolX,PolY,PolZ,InitX,InitY,InitZ,InitT,InitKE= np.loadtxt('0.001.txt', skiprows = 2, unpack=True)

z_avg = np.mean(z)

print(thickness, z_avg)
```


</details>


<details>
<summary>find_efficiency.sh</summary>


```bash
# !/bin/sh
for i in $(seq 0.01 0.01 1)
do

	cd $i 
	
	sed 's/change_this/'"$i"'/g' ../stopping_efficiency.py > ./stopping_efficiency.py 
	python3 stopping_efficiency.py >> ../efficiency.txt

	sed 's/change_this/'"$i"'/g' ../avg_stopp.py > ./avg_stopp.py 
	python3 avg_stopp.py >> ../avg_stopp.txt

	cd ..

done 

gnuplot stopping_analysis.gpl
```


</details>

<details>
<summary>create_plots.sh</summary>


```bash
# !/bin/sh
# bash script to create the plots for each of the different thicknesses sampled for
# the degrader

mkdir analysis 

# loops over all the data folders for thickness 0 to 1 mm degraders 
for i in $(seq 0.01 0.01 1)
do
	# move into analysis folder
	cd analysis 

	# makes directory in analysis for the thickness being analysed 
	mkdir $i

    # move back to main directory
	cd ../

    # copies the gnuplot gpl file, and the styles for gpl file, and the python 
    # script used to find mean momentum for each zntuple
	cp -r momentum_v_z.gpl x_and_y_v_x.gpl stopping_distr.gpl nature.journal bluegold-sl.colour find_mean_step.py ./$i

    # move into the thickness being analysed folder that holds the data
	cd $i

    # prints to screen which z the python script is being performed on
	echo 'finding the mean momentum at each z value along gas cell'

	# runs python script
	python3 find_mean_step.py 

    # prints to terminal that the plots are being made 
    echo 'generating plots for thickness =' $i 'mm'

    # call gnuplot

    echo 'plotting momentum versus z plots'
	gnuplot momentum_v_z.gpl 

    # creates folder to organise the momentum plots into 
    mkdir ../analysis/$i/momentum_v_z
	mv ./*.pdf ../analysis/$i/momentum_v_z

    echo 'plotting z stopping distribution'
	gnuplot stopping_distr.gpl 

    # creates folder to organise the stopping distr. plots into
	mkdir ../analysis/$i/stopping_distr
	mv ./*.pdf ../analysis/$i/stopping_distr
    
    echo 'plotting x and y plots'
	gnuplot x_and_y_v_x.gpl 

    # creates folder to organise files, keeps all x and y plots together
	mkdir ../analysis/$i/x_and_y
	mv ./*.pdf ../analysis/$i/x_and_y

    # moves the graphs and gifs to the relevant folders 
	mv ./*.gif ../analysis/$i

    # back to main directory 
	cd ..

done

# creating the stopping distr. gif 
echo 'plotting z stopping distribution gif'
gnuplot z_stop_gif.gpl

mv ./*.gif ./analysis/
```


</details>

## Results and analysis

The figures below show the stopping efficiency versus the degrader thickness for each of the degrader materials, each of the materials show a distribution of efficiency over specific degrader thickness values. The peak efficiency values are similar for each being approximately 0.8, the main difference is the width of the distribution. Mylar has the largest distribution, this suggests there are more values of degrader thickness for mylar that stops the muons within the cell than graphite and silver. Silver only has stopping efficiency values between approximately 0.1 mm and 0.25 mm this suggests many of the available thickness values will either have a stopping efficiency close to the peak or zero with very little in between. Whereas graphite and mylar have more possible thickness values as they have larger standard deviations, with mylar having the widest distribution. 

<img width="890" height="440" alt="stopping_efficiency_v_thickness" src="https://github.com/user-attachments/assets/980f87c5-6247-4c5f-bba1-b418fee21b72" />

The figures below show the average stopping distance versus the thickness, this plot is useful because it enables you to read off a desired average stopping distance and able to pick the thickness range which could achieve this. For example the plots above show the thickness needed for a stopping efficiency but though two thickness values have the same stopping efficiency they will stop the muons in different parts of the cell. For mylar both thicknesses ~0.5 mm and ~0.8 mm have efficiency values close ~50 % but when looking at the plots below their average stopping distances were towards the end of the cell for ~0.5 mm and nearer the start for ~0.8 mm. 

<img width="1005" height="449" alt="avg_stopping_dist_v_thickness" src="https://github.com/user-attachments/assets/a9e18caf-3b82-47db-9adf-d04f4b68d1dd" />

The gifs below show for each degrader material the z stopping distribution as a function of thickness, where the muons is stopped is important for when adding the electric and picking where to place the electric field, as different thicknesses may be better for different placements. For each of the degraders as the thickness increases the stopping distribution moves closer to behind the degrader, this suggests that if the electric field is placed closer to the degrader the thicker you may want the degrader and vice versa, as you would want the electric field where the muons begin to slow down. 
### Graphite
![z_stop_new (2)](https://github.com/user-attachments/assets/5f4cb0a9-dbc5-45e3-8ba3-aed98c76a2b2) 

### Mylar
![z_stop_new (3)](https://github.com/user-attachments/assets/c31b0d86-246d-43fd-b981-86c6113097ce)

### Silver
![z_stop (3)](https://github.com/user-attachments/assets/fbc02379-5e30-47eb-b553-6fbf376fcbbd)


# Choosing cell dimensions 
## Cell radius 
The radius of the cell was sampled between 0.5 mm and 40 mm in steps of 0.5 mm using the bash script below, sample_radius.sh. A key feature of the cell radius is that it needs to be big enough that it can fit the beam, to evaluate this easily the x and y positions were plotted, as shown below. These gifs show as a function of z the x and y positions, and for radii 5 mm and 10 mm the beam does not fit in the cell, shown by the muons outside the diameter of the cell, demonstrating that the beam is being scattered by the cell. But for radii values 20, 30 and 40 mm the beam the scattering does not appear, and the beam remains in the cell. Both the x and y plots and the momentum plots shown below were made using the gpl script shown below, x_and_y_v_x.gpl. 
<details>
<summary>sample_radius.sh</summary>


```bash
# !/bin/sh

mkdir cell_radius
cd cell_radius

for radius in $(seq 0.5 0.5 40)
do
    # makes directory for radius
    mkdir $radius

    # coping the input file into the directory corresponds to radius being run
    cp ../high_energy.g4bl ../BEAM_100K.txt ./$radius

    # moves into the directory for radius being sampled
    cd $radius

    # prints the current working directory
    pwd 

    # runs simulation in the correct radius directory
    g4bl high_energy.g4bl cell_radius=$radius > g4_out.txt

    # prints which radiusthe simulation is being run with 
    echo "Running simulation for radius = "$radius

    # move to previous directory
    cd ..
done
```


</details>

<details>
<summary>x_and_y_v_x.gpl</summary>

```
# Load styles
load "./nature.journal"
load "./bluegold-sl.colour"

set format y '%1.0f'
set format x '%1.0f'

################################ x versus y #############################################

set term pdfcairo
set autoscale 

# Set axis labels
set xlabel "z (mm)"
set ylabel "x (mm)"

#set output 'z_v_x.pdf'

# using autoscale
#files(n) = sprintf('Z%d.txt', n)
#do for [i=10:510:10] {p files(i) u 3:1 notitle}

# Set axis labels
set xlabel "x (mm)"
set ylabel "y (mm)"

set output 'x_v_y.pdf'

files(n) = sprintf('Z%d.txt', n)
do for [i=10:510:10] {p files(i) u 1:2 title sprintf('z = %d mm', i)}

############################## Px versus Py #########################################
# Set axis labels
set xlabel "P_x (MeV/c)"
set ylabel "P_y (MeV/c)"

set output 'px_v_py.pdf'

files(n) = sprintf('Z%d.txt', n)
do for [i=10:510:10] {p files(i) u 4:5 title sprintf('z = %d mm', i)}

########################################### Gifs ######################################
set term gif animate delay 50 loop 0 

set output 'x_y.gif'

# Set axis labels
set xlabel "x (mm)"
set ylabel "y (mm)"

# using autoscale
files(n) = sprintf('Z%d.txt', n)
do for [i=10:510:10] {p[-40:40][-40:40] files(i) u 1:2 title sprintf('z = %d mm', i)}

set output 'px_py.gif'
set term gif animate delay 50 loop 0 

# Set axis labels
set xlabel "P_x (MeV/c)"
set ylabel "P_y (MeV/c)"

# using autoscale
files(n) = sprintf('Z%d.txt', n)
do for [i=10:510:10] {p[-10:10][-10:10] files(i) u 4:5 title sprintf('z = %d mm', i)}

exit 
```


</details>

### Radius = 5 mm

![x_y](https://github.com/user-attachments/assets/ffb740de-cebd-4f1f-8326-652ecb27532e)

### Radius = 10 mm 
![x_y](https://github.com/user-attachments/assets/be27497d-2d37-4587-a4b0-1fd8200e4ad8)

### Radius = 20 mm 
![x_y](https://github.com/user-attachments/assets/ead2e9c6-5f2b-409a-93c2-1559f8dd89fb)

### Radius = 30 mm 
![x_y](https://github.com/user-attachments/assets/dd6b5d9e-c8d8-43dc-a874-14908281a834)

### Radius = 40 mm 
![x_y](https://github.com/user-attachments/assets/95cd3244-9450-4deb-a40c-d1e02f17b111)

## Momentum 
The gifs shown below are the x and y momentum components as a function of z, these demonstrate that as the radius increases the momentum values become more concentrated, and less widely distributed. This could be because the beam is able to make it into the cell and so interacts with the helium gas more and the degrader. 
### Radius = 5 mm 
![px_py](https://github.com/user-attachments/assets/c02661c3-1979-4009-9666-190a3c513fd8)

### Radius = 10 mm 
![px_py](https://github.com/user-attachments/assets/d13cca5b-6e0c-4c07-a99b-325895a560e8)

### Radius = 20 mm 
![px_py](https://github.com/user-attachments/assets/70609815-5b3a-4a36-9bf7-f3e1e3fed97f)

### Radius = 30 mm 
![px_py](https://github.com/user-attachments/assets/b4c5913e-4213-4aad-90a8-7f716f5de1dd)

### Radius = 40 mm
![px_py](https://github.com/user-attachments/assets/2740cc91-95b1-4821-a6e7-009692a62497)

## Stopping plots 
The plots below show the stopping efficiency and the average stopping distance as a function of cell radius, from these plots it is shown that the efficiency and average stopping distance remains constant after a radius of approximately 20 mm. To ensure this was maintained and to make sure that the beam could fit within the gas cell 30 mm was chosen. To produce the plots shown below the following scripts were used.

<details>
<summary>stopping_analysis.gpl</summary>


```
# Load styles
load "./nature.journal"
load "./bluegold-sl.colour"

set term pdfcairo
set autoscale 

# Set axis labels
set xlabel "Cell radius (mm)"
set ylabel "Stopping efficiency of muons"


set output 'stopping_efficiency.pdf'

# plots the z stopping distance distribution
p[0:40][0:1] 'efficiency.txt' u 1:2 w l notitle

# Set axis labels
set xlabel "Cell radius (mm)"
set ylabel "Average stopping distance (mm)"

set output 'avg_stopp.pdf'

# plots the z stopping distance distribution
p 'avg_stopp.txt' u 1:2 w l notitle

exit
```



</details>

<details>
<summary>efficiency_radius.sh</summary>


```bash
# !/bin/sh
for i in $(seq 1.5 0.5 40)
do

	cd $i 
	
	sed 's/change_this/'"$i"'/g' ../stopping_efficiency.py > ./stopping_efficiency.py 
	python3 stopping_efficiency.py >> ../efficiency.txt

	sed 's/change_this/'"$i"'/g' ../avg_stopp.py > ./avg_stopp.py 
	python3 avg_stopp.py >> ../avg_stopp.txt

	cd ..

done 

gnuplot stopping_analysis.gpl
```


</details>



<img width="1100" height="388" alt="cell_radius_eff_and_avg_stop" src="https://github.com/user-attachments/assets/20f0c5e0-2dfe-4c67-a4aa-7e79812d5e64" />
