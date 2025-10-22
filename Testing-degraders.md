# Changing degrader thicknesses 
To see how thick to make each degrader after each 100 mm gas cell will first look at how the distribution changes through the cell when it is simulated as shown below, a degrader at the start of the cell, and another in the middle.

<img width="721" height="250" alt="image" src="https://github.com/user-attachments/assets/89fe228a-288f-4f29-ba39-d773dff744fd" />

The distributions shown below are for the beam as defined in the snippet below, without sigmaX and sigmaY, this is to compare to when they are set to 5 mm shown after. 

```
# mean momentum value chosen for Gaussian beam
param Ek=4 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-$cell_start sigmaX=0 sigmaY=0 meanMomentum=$P sigmaP=0.02*$P nEvents=10000 particle=mu+

```

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/2cad6434-0db0-4deb-963c-18db1e427e58" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/768feaad-648c-48cd-86e1-b2f741777c40" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/f7e9355c-509d-4d09-913c-219f899c27a3" />

The distributions shown below are for when the x and y sigmas were set to 5 mm, the main difference to without is the initial distribution at z = 10 mm looks narrower and shifted towards lower energy values. This is advantageous for lowering the energy of the beam. A gif is shown below to show how the distribution changes as a function of z, the distribution appears to remain constant for a majority of the first half of the cell, keeping a similar width but moving to lower energy values. Until after 300 mm when the distribution moves to lower energy values, the energy is lost quicker when the muon energy falls below 1 MeV this may be because the electric field was having a larger impact. 

```
# mean momentum value chosen for Gaussian beam
param Ek=4 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-$cell_start sigmaX=5 sigmaY=5 meanMomentum=$P sigmaP=0.02*$P nEvents=10000 particle=mu+
```

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/b7efe1b8-e350-405b-8f68-2d98fbaffd51" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/25e04e77-3703-4481-9bb6-aad6becdaa01" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/7014b78e-0352-4acc-8172-d573ccae2093" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/d9516934-6db9-443d-9ff2-41676d12537c" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/f8a9406e-356e-4030-a4d8-c913f6c53f61" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/d090376f-646f-453e-b42f-587edc158ca3" />


![energy_dist](https://github.com/user-attachments/assets/8d76bb10-7caa-4ed3-a6a2-dba9963c48e6)

![energy_v_time_log_coded](https://github.com/user-attachments/assets/f6d402e5-837c-4fc7-a871-a477376878cb)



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
param -unset E_field_magnitude_back=3

param -unset factor_back=0.5
param -unset position_back=$cell_start+($cell_length*$factor_back)
param -unset field_len_back=$cell_length-($position_back-$cell_start)

# electric field / MV/m
param -unset E_field_magnitude_for=0.024

param -unset factor_for=0.5
param -unset position_for=$cell_start+($cell_length*$factor_for)
param -unset field_len_for=$cell_length-($position_for-$cell_start)

****************************Placing the gas cell*************************************

# define He-4 gas at some density and temperature
material He Z=2 A=$MHe state=g density=$He_density temperature=$He_temp pressure=$Pressure

# creating the gas cell and placing the cell
tubs gas_cell outerRadius=$cell_radius length=$cell_length*0.5 material=He color=0,1,0
place gas_cell z=$cell_start+($cell_length*0.5)/2

# creating the gas cell and placing the cell
tubs gas_cell_two outerRadius=$cell_radius length=$cell_length*0.5 material=He color=0,0,1
place gas_cell_two z=$cell_start*1.2+($cell_length)*0.75

*******************************Degrader parameters**************************************
* degrader thickness in mm

# in mm
param -unset degrader_thickness=0.80

param -unset degrader2_thickness=0.005

# in K
param degrader_temp=298

# defining the degrader and placing the degrader
tubs degrader outerRadius=$cell_radius length=$degrader_thickness material=MYLAR color=1,0,0 
place degrader z=0.9*$cell_start

# defining the degrader and placing the degrader
tubs degrader_two outerRadius=$cell_radius length=$degrader2_thickness material=MYLAR color=1,0,0 
place degrader_two z=$cell_start*1.1+$cell_length*0.5

*****************************Fields****************************************************

************************Electric field*************************************************
# want to have an artifical spike in the electric field at position along the cell

fieldexpr E_backward length=$cell_length*0.5 radius=$cell_radius Ez=-$E_field_magnitude_back 


fieldexpr E_forward length=$cell_start+$cell_length*0.5 radius=$cell_radius Ez=$E_field_magnitude_for 

place E_forward z=$cell_start*1.2+($cell_length)*0.75
place E_backward z=$cell_start+($cell_length*0.5)/2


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
param Ek=4 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-$cell_start sigmaX=5 sigmaY=5 meanMomentum=$P sigmaP=0.*$P nEvents=10000 particle=mu+

************************Setting up the tuples*****************************************

fieldntuple field file=field z=-10,1010,10 format=ascii

**************************zntuple*****************************************************

zntuple zloop=$cell_start:($cell_start+$cell_length):10 format=asciiExtended

***********************beamlossntuple trace profile***********************************

beamlossntuple $He_density filename=beamloss require=(z>$cell_start&&z<$cell_start+$cell_length&&(Pz*Pz+Py*Py+Px*Px)<0.0000000001&&PDGid==-13&&(x*x+y*y<$cell_radius*$cell_radius)) format=asciiExtended

profile filename=profile.txt particle=mu+ zloop=-$cell_start:($cell_start+$cell_length):10 coordinates=centerline

*****************************timentuples***********************************************

do tim 0 2500
  timentuple time_output file=time_output time=$tim format=asciiExtended referenceParticle=1
enddo 

```



</details>


## Between 1 MeV and 2.5 MeV

<img width="484" height="224" alt="image" src="https://github.com/user-attachments/assets/8c7e1855-4ebd-4a73-9059-f6510742692f" />

To see what impact different degrader thicknesses had on various input energies sampled the thickness of the of the degrader shown in the diagram above, kept the negative electric field to see how the energies how were affected by the e-field after being lowered by the degrader. The beam was defined with a 2 % momentum, and 5 mm sigma x and y. The values used in the plots shown below were taken from the zntuple at z = 10 mm. The average values were calculated using the python script shown below, and written to file using the bash script get_vals.sh. 

<details>

<summary>sample_thickness_energy.sh</summary>


```bash

# !/bin/sh
# this bash script samples the thickness of the degrader between 0.01 mm and 1 mmm in
# steps of 0.01 mm

for energy in $(seq 1 0.5 2.5)
do 

  mkdir $energy
  cd $energy

  for thickness in $(seq 0.01 0.01 0.1)
  do 
      # makes directory for thickness
      mkdir $thickness

      # coping the input file into the directory corresponds to thickness being run
      cp -r ../input.g4bl ./$thickness

      # moves into the directory for thickness being sampled
      cd $thickness

      # prints the current working directory
      pwd 

      # prints which thickness the simulation is being run with 
      echo "Running simulation for thickness = "$thickness 'mm'

      # runs simulation in the correct thickness directory
      apptainer run --app g4blmpi ~/g4blmpi_muoncooling_20250821.sif 16 input.g4bl degrader_thickness=$thickness Ek=$energy > g4_out.txt

      mkdir zntuples
      mv Z* ./zntuples

      cd zntuples
      bash ~/sort_by_energy.sh

      cd ..

      gnuplot ~/gpls/energy_plot.gpl

      # move to previous directory
      cd ..

  done 

  cd ..

done 

```


</details>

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
param -unset E_field_magnitude_back=3

param -unset factor_back=0.5
param -unset position_back=$cell_start+($cell_length*$factor_back)
param -unset field_len_back=$cell_length-($position_back-$cell_start)

# electric field / MV/m
param -unset E_field_magnitude_for=0.024

param -unset factor_for=0.5
param -unset position_for=$cell_start+($cell_length*$factor_for)
param -unset field_len_for=$cell_length-($position_for-$cell_start)

****************************Placing the gas cell*************************************

# define He-4 gas at some density and temperature
material He Z=2 A=$MHe state=g density=$He_density temperature=$He_temp pressure=$Pressure

# creating the gas cell and placing the cell
tubs gas_cell outerRadius=$cell_radius length=$cell_length*0.1 material=He color=0,1,0
place gas_cell z=$cell_start+(($cell_length*0.1)*0.5)

# creating the gas cell and placing the cell
#tubs gas_cell_three outerRadius=$cell_radius length=$cell_length*0.4 material=He color=0,1,0
#place gas_cell_three z=312

# creating the gas cell and placing the cell
#tubs gas_cell_two outerRadius=$cell_radius length=$cell_length*0.5 material=He color=0,0,1
#place gas_cell_two z=764

*******************************Degrader parameters**************************************
* degrader thickness in mm

# in mm
param -unset degrader_thickness=0.80

param -unset degrader2_thickness=0.001

param -unset degrader3_thickness=0.010

# in K
param degrader_temp=298

# defining the degrader and placing the degrader
tubs degrader outerRadius=$cell_radius length=$degrader_thickness material=MYLAR color=1,0,0 
place degrader z=0.9*$cell_start

# defining the degrader and placing the degrader
tubs degrader_three outerRadius=$cell_radius length=$degrader3_thickness material=MYLAR color=1,0,0 
#place degrader_three z=111


# defining the degrader and placing the degrader
tubs degrader_two outerRadius=$cell_radius length=$degrader2_thickness material=MYLAR color=1,0,0 
#place degrader_two z=513

*****************************Fields****************************************************

************************Electric field*************************************************
# want to have an artifical spike in the electric field at position along the cell

fieldexpr E_backward length=$cell_length*0.1 radius=$cell_radius Ez=-$E_field_magnitude_back 


#fieldexpr E_forward length=$cell_start+$cell_length*0.5 radius=$cell_radius Ez=$E_field_magnitude_for 

#place E_forward z=$cell_start*1.2+($cell_length)*0.75
place E_backward z=$cell_start+($cell_length*0.1)/2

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
param -unset Ek=4 
param M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-$cell_start sigmaX=5 sigmaY=5 meanMomentum=$P sigmaP=0.02*$P nEvents=10000 particle=mu+

************************Setting up the tuples*****************************************

fieldntuple field file=field z=-10,1010,10 format=ascii

**************************zntuple*****************************************************

zntuple zloop=$cell_start:($cell_start+$cell_length):10 format=asciiExtended

***********************beamlossntuple trace profile***********************************

beamlossntuple $He_density filename=beamloss require=(z>$cell_start&&z<$cell_start+$cell_length&&(Pz*Pz+Py*Py+Px*Px)<0.0001&&PDGid==-13&&(x*x+y*y<$cell_radius*$cell_radius)) format=asciiExtended

profile filename=profile.txt particle=mu+ zloop=-$cell_start:($cell_start+$cell_length):10 coordinates=centerline

*****************************timentuples***********************************************

do tim 0 2500
  timentuple time_output file=time_output time=$tim format=asciiExtended referenceParticle=1
enddo 

```


</details>

<details>

<summary>get_val.sh</summary>

```bash


for energy in $(seq 1 0.5 2.5)
do 

  cd $energy

  rm values.txt
  
  for thickness in $(seq 0.01 0.01 0.1)
  do 


      # moves into the directory for thickness being sampled
      cd $thickness

      # prints the current working directory
      pwd 

      cd zntuples

      python3 ~/python/energy_no_muon.py

     (echo $thickness ; sed '1!d' E_mean_no_muons_z.txt ) >> ../../values.txt


      cd ../..

  done 

  cd ..

done 

```


</details>

<details>

<summary>multiplot_degraders_comparison.gpl</summary>

```
# Load styles
load "~/gpls/nature.journal"
load "~/gpls/bluegold-sl.colour"

set term pdfcairo
set key top right

# Set axis labels
set ylabel "Mean energy (eV)"
set xlabel "z (mm)"

# Set axis labels
set xlabel "Degrader thickness (mm)"
set ylabel 'Mean energy (MeV)'


set output 'multiplot.pdf'

set multiplot layout 1,2 columns


set ylabel 'N_{f}/N_{i}'

p[][] '4_meV_beam/values.txt' u 1:($4/10000) w lp pt 7 ps 0.4 title '4 MeV', \
           'middle_energy/1.0/values.txt' u 1:($4/10000) w lp pt 7 ps 0.4 title '1 MeV' , \
           'middle_energy/1.5/values.txt' u 1:($4/10000) w lp pt 7 ps 0.4 title '1.5 MeV', \
           'middle_energy/2.0/values.txt' u 1:($4/10000) w lp pt 7 ps 0.4 title '2.0 MeV', \
           'middle_energy/2.5/values.txt' u 1:($4/10000) w lp pt 7 ps 0.4 title '2.5 MeV'


set ylabel 'E_{f}/E_{i}'

p[][] '4_meV_beam/values.txt' u 1:($3/4) w lp pt 7 ps 0.4 title '4 MeV', \
           'middle_energy/1.0/values.txt' u 1:($3/4) w lp pt 7 ps 0.4 title '1 MeV' , \
           'middle_energy/1.5/values.txt' u 1:($3/4) w lp pt 7 ps 0.4 title '1.5 MeV', \
           'middle_energy/2.0/values.txt' u 1:($3/4) w lp pt 7 ps 0.4 title '2.0 MeV', \
           'middle_energy/2.5/values.txt' u 1:($3/4) w lp pt 7 ps 0.4 title '2.5 MeV'

unset multiplot 



set output 'comparison_number.pdf'

set ylabel 'N_{f}/N_{i}'

p[][] '4_meV_beam/values.txt' u 1:($4/10000) w lp pt 7 ps 0.4 title '4 MeV', \
           'middle_energy/1.0/values.txt' u 1:($4/10000) w lp pt 7 ps 0.4 title '1 MeV' , \
           'middle_energy/1.5/values.txt' u 1:($4/10000) w lp pt 7 ps 0.4 title '1.5 MeV', \
           'middle_energy/2.0/values.txt' u 1:($4/10000) w lp pt 7 ps 0.4 title '2.0 MeV', \
           'middle_energy/2.5/values.txt' u 1:($4/10000) w lp pt 7 ps 0.4 title '2.5 MeV'



set output 'comparison_energy.pdf'

set ylabel 'E_{f}/E_{i}'


p[][] '4_meV_beam/values.txt' u 1:($3/4) w lp pt 7 ps 0.4 title '4 MeV', \
           'middle_energy/1.0/values.txt' u 1:($3/4) w lp pt 7 ps 0.4 title '1 MeV' , \
           'middle_energy/1.5/values.txt' u 1:($3/4) w lp pt 7 ps 0.4 title '1.5 MeV', \
           'middle_energy/2.0/values.txt' u 1:($3/4) w lp pt 7 ps 0.4 title '2.0 MeV', \
           'middle_energy/2.5/values.txt' u 1:($3/4) w lp pt 7 ps 0.4 title '2.5 MeV'


set output 'multiplot_no_4.pdf'

set multiplot layout 1,2 columns

set xlabel "Degrader thickness (microns)"

set ylabel 'N_{f}/N_{i}'

p[][] 'middle_energy/1.0/values.txt' u ($1*1e3):($4/10000) w lp pt 7 ps 0.4 title '1 MeV' , \
           'middle_energy/1.5/values.txt' u ($1*1e3):($4/10000) w lp pt 7 ps 0.4 title '1.5 MeV', \
           'middle_energy/2.0/values.txt' u ($1*1e3):($4/10000) w lp pt 7 ps 0.4 title '2.0 MeV', \
           'middle_energy/2.5/values.txt' u ($1*1e3):($4/10000) w lp pt 7 ps 0.4 title '2.5 MeV'


set ylabel 'E_{f}/E_{i}'

p[][] 'middle_energy/1.0/values.txt' u ($1*1e3):($3/4) w lp pt 7 ps 0.4 title '1 MeV' , \
           'middle_energy/1.5/values.txt' u ($1*1e3):($3/4) w lp pt 7 ps 0.4 title '1.5 MeV', \
           'middle_energy/2.0/values.txt' u ($1*1e3):($3/4) w lp pt 7 ps 0.4 title '2.0 MeV', \
           'middle_energy/2.5/values.txt' u ($1*1e3):($3/4) w lp pt 7 ps 0.4 title '2.5 MeV'

unset multiplot 




set output 'comparison_energy_no_4.pdf'

set ylabel 'E_{f}/E_{i}'

set xlabel "Degrader thickness (mm)"

p[0:0.2][] 'middle_energy/1.0/values.txt' u 1:($3/4) w lp pt 7 ps 0.4 title '1 MeV' , \
           'middle_energy/1.5/values.txt' u 1:($3/4) w lp pt 7 ps 0.4 title '1.5 MeV', \
           'middle_energy/2.0/values.txt' u 1:($3/4) w lp pt 7 ps 0.4 title '2.0 MeV', \
           'middle_energy/2.5/values.txt' u 1:($3/4) w lp pt 7 ps 0.4 title '2.5 MeV'


set output 'comparison_number_no_4.pdf'

set xlabel "Degrader thickness (mm)"

set ylabel 'N_{f}/N_{i}'

set key bottom left

p[][] 'middle_energy/1.0/values.txt' u 1:($4/10000) w lp pt 7 ps 0.4 title '1 MeV' , \
           'middle_energy/1.5/values.txt' u 1:($4/10000) w lp pt 7 ps 0.4 title '1.5 MeV', \
           'middle_energy/2.0/values.txt' u 1:($4/10000) w lp pt 7 ps 0.4 title '2.0 MeV', \
           'middle_energy/2.5/values.txt' u 1:($4/10000) w lp pt 7 ps 0.4 title '2.5 MeV'


exit 
```


</details>

<details>

<summary>energy_no_muon.py</summary>

```python

# extracts all the parameters from the zntuple 
# calculates the mean value of magnitude of the momentum and writes them to a text file 
# for plotting 

import numpy as np 

# parameters of the cell ran by simulation 
cell_length = 1000
cell_start = 10
step = 0.1
N = 100 

# opens new file for data to be written to 
open('E_mean_no_muons_z.txt', 'x')

# loops over each of the zntuples files and extracts the momentum and finds the mean
for i in range (10, 1010, 10):
  file = 'Z' + str(int(i)) + '.txt'
  x,y,z,Px,Py,Pz,t,PDGid,EventID,TrackID,ParentID,Weight,Bx,By,Bz,Ex,Ey,Ez,ProperTime,PathLength,PolX,PolY,PolZ,InitX,InitY,InitZ,InitT,InitKE= np.loadtxt(file, unpack=True)
  
  # finds the mean and the average value 
  P = (Px**2 + Py**2 + Pz**2)
  #np.delete(P, np.where(P == nan))

  P = P[~np.isnan(P)]
  P_mean = np.mean(P)
  E_mean = P_mean/(2*105.66)
  z = z[~np.isnan(z)]
  number_of_muons = len(z)
  z = np.mean(z)


  t = t[~np.isnan(t)]
  time = np.mean(t)

  # writes the values to file
  with open('E_mean_no_muons_z.txt', 'a') as f:
  	f.write(str(z) + ' ' + str(E_mean)+ ' ' + str(number_of_muons) +' ' + str(time) + '\n')

  f.close()
```

</details>


From the plots shown below, can see that the input beam of 1 MeV follows a different trend than the other input energies over the same range of thicknesses, with the number of muons making it through and the energy they have dropping quickly for thicknesses greater than 50 microns. Want to keep as many muons as possible and so will pick a thickness below 50 microns. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/56e6370e-ef83-4b2c-b849-1155e71709c8" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/77d5625b-2a92-4beb-91dc-bfdbd21b7af4" />


## Run one 

<img width="544" height="278" alt="image" src="https://github.com/user-attachments/assets/61be4fd1-1166-4985-a5ea-3c9d0cffcb2e" />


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
param -unset E_field_magnitude_back=3

param -unset factor_back=0.5
param -unset position_back=$cell_start+($cell_length*$factor_back)
param -unset field_len_back=$cell_length-($position_back-$cell_start)

# electric field / MV/m
param -unset E_field_magnitude_for=0.024

param -unset factor_for=0.5
param -unset position_for=$cell_start+($cell_length*$factor_for)
param -unset field_len_for=$cell_length-($position_for-$cell_start)

****************************Placing the gas cell*************************************

# define He-4 gas at some density and temperature
material He Z=2 A=$MHe state=g density=$He_density temperature=$He_temp pressure=$Pressure

# creating the gas cell and placing the cell
tubs gas_cell outerRadius=$cell_radius length=$cell_length*0.1 material=He color=0,1,0
place gas_cell z=$cell_start+(($cell_length*0.1)*0.5)

# creating the gas cell and placing the cell
tubs gas_cell_three outerRadius=$cell_radius length=$cell_length*0.4 material=He color=0,1,0
place gas_cell_three z=312

# creating the gas cell and placing the cell
tubs gas_cell_two outerRadius=$cell_radius length=$cell_length*0.5 material=He color=0,0,1
#place gas_cell_two z=764

*******************************Degrader parameters**************************************
* degrader thickness in mm

# in mm
param -unset degrader_thickness=0.80

param -unset degrader2_thickness=0.001

param -unset degrader3_thickness=0.05

# in K
param degrader_temp=298

# defining the degrader and placing the degrader
tubs degrader outerRadius=$cell_radius length=$degrader_thickness material=MYLAR color=1,0,0 
place degrader z=0.9*$cell_start

# defining the degrader and placing the degrader
tubs degrader_three outerRadius=$cell_radius length=$degrader3_thickness material=MYLAR color=1,0,0 
place degrader_three z=111


# defining the degrader and placing the degrader
tubs degrader_two outerRadius=$cell_radius length=$degrader2_thickness material=MYLAR color=1,0,0 
#place degrader_two z=513

*****************************Fields****************************************************

************************Electric field*************************************************
# want to have an artifical spike in the electric field at position along the cell

fieldexpr E_backward length=$cell_length*0.1 radius=$cell_radius Ez=-$E_field_magnitude_back


#fieldexpr E_forward length=$cell_start+$cell_length*0.5 radius=$cell_radius Ez=$E_field_magnitude_for 

#place E_forward z=$cell_start*1.2+($cell_length)*0.75
place E_backward z=$cell_start+($cell_length*0.1)/2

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
param Ek=4 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-$cell_start sigmaX=5 sigmaY=5 meanMomentum=$P sigmaP=0.02*$P nEvents=10000 particle=mu+

************************Setting up the tuples*****************************************

fieldntuple field file=field z=-10,1010,10 format=ascii

**************************zntuple*****************************************************

zntuple zloop=$cell_start:($cell_start+$cell_length):10 format=asciiExtended

***********************beamlossntuple trace profile***********************************

beamlossntuple $He_density filename=beamloss require=(z>$cell_start&&z<$cell_start+$cell_length&&(Pz*Pz+Py*Py+Px*Px)<0.0001&&PDGid==-13&&(x*x+y*y<$cell_radius*$cell_radius)) format=asciiExtended

profile filename=profile.txt particle=mu+ zloop=-$cell_start:($cell_start+$cell_length):10 coordinates=centerline

*****************************timentuples***********************************************

do tim 0 2500
  timentuple time_output file=time_output time=$tim format=asciiExtended referenceParticle=1
enddo 

```


</details>


Using the plots shown above decided to use 50 microns, simulating the cell shown above the opposing electric field was left at -3.0 MV/m, and the initial degrader left at 800 microns. The impact of the degrader was shown in the distribution for z = 120 mm, and distribution at z = 100 mm shows how it was right before the degrader placed at 111 mm. The distribution as expected was broadened by the degrader, and the mean energy shifted to a lower value at approximately 1.2 MeV from 1.5 MeV. The distribution at z = 120 mm without the second degrader is also shown below to show how the distribution has shifted due to the degrader and electric field. 

### z = 100 mm (before second degrader)

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/07e1e40b-3f70-496b-b85c-9e1c9746e873" />

### z = 120 mm (just after second degrader)

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/4454bdab-cb4e-4090-a8ff-da1b28632b98" />

### z = 10 mm (after first degrader)

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/25a8218a-3a1b-4138-9da7-4043dc6bda69" />

![energy_v_time_log_coded](https://github.com/user-attachments/assets/aaacaf2e-60ab-4365-b7da-dec159a58141)




### Without 50 microns at z = 120 mm 

This shows the distribution at z = 120 mm for the cell without the second degrader at z = 111 mm and instead only has the electric field to slow it down until it reaches the degrader half way down the cell. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/7014b78e-0352-4acc-8172-d573ccae2093" />



## Run two 

<img width="745" height="281" alt="image" src="https://github.com/user-attachments/assets/45501a57-a747-4a18-bba2-1903a56fbbcf" />

Due to the previous degrader the distribution is lower than without, and so decided to lower the electric field after the degrader and simulated the cell shown in the diagram above. 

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
param -unset E_field_magnitude_back=3
param -unset E_field_magnitude_back2=2

param -unset factor_back=0.5
param -unset position_back=$cell_start+($cell_length*$factor_back)
param -unset field_len_back=$cell_length-($position_back-$cell_start)

# electric field / MV/m
param -unset E_field_magnitude_for=0.024

param -unset factor_for=0.5
param -unset position_for=$cell_start+($cell_length*$factor_for)
param -unset field_len_for=$cell_length-($position_for-$cell_start)

****************************Placing the gas cell*************************************

# define He-4 gas at some density and temperature
material He Z=2 A=$MHe state=g density=$He_density temperature=$He_temp pressure=$Pressure

# creating the gas cell and placing the cell
tubs gas_cell outerRadius=$cell_radius length=$cell_length*0.1 material=He color=0,1,0
place gas_cell z=$cell_start+(($cell_length*0.1)*0.5)

# creating the gas cell and placing the cell
tubs gas_cell_three outerRadius=$cell_radius length=$cell_length*0.1 material=He color=0,1,0
place gas_cell_three z=162

# creating the gas cell and placing the cell
tubs gas_cell_two outerRadius=$cell_radius length=$cell_length*0.5 material=He color=0,0,1
#place gas_cell_two z=764

*******************************Degrader parameters**************************************
* degrader thickness in mm

# in mm
param -unset degrader_thickness=0.80

param -unset degrader2_thickness=0.001

param -unset degrader3_thickness=0.05

# in K
param degrader_temp=298

# defining the degrader and placing the degrader
tubs degrader outerRadius=$cell_radius length=$degrader_thickness material=MYLAR color=1,0,0 
place degrader z=0.9*$cell_start

# defining the degrader and placing the degrader
tubs degrader_three outerRadius=$cell_radius length=$degrader3_thickness material=MYLAR color=1,0,0 
place degrader_three z=111


# defining the degrader and placing the degrader
tubs degrader_two outerRadius=$cell_radius length=$degrader2_thickness material=MYLAR color=1,0,0 
#place degrader_two z=513

*****************************Fields****************************************************

************************Electric field*************************************************
# want to have an artifical spike in the electric field at position along the cell

fieldexpr E_backward length=$cell_length*0.1 radius=$cell_radius Ez=-$E_field_magnitude_back

fieldexpr E_backward2 length=$cell_length*0.1 radius=$cell_radius Ez=-$E_field_magnitude_back2

#fieldexpr E_forward length=$cell_start+$cell_length*0.5 radius=$cell_radius Ez=$E_field_magnitude_for 

#place E_forward z=$cell_start*1.2+($cell_length)*0.75
place E_backward z=$cell_start+($cell_length*0.1)/2
place E_backward2 z=162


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
param Ek=4 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-$cell_start sigmaX=5 sigmaY=5 meanMomentum=$P sigmaP=0.02*$P nEvents=10000 particle=mu+

************************Setting up the tuples*****************************************

fieldntuple field file=field z=-10,1010,10 format=ascii

**************************zntuple*****************************************************

zntuple zloop=$cell_start:($cell_start+$cell_length):10 format=asciiExtended

***********************beamlossntuple trace profile***********************************

beamlossntuple $He_density filename=beamloss require=(z>$cell_start&&z<$cell_start+$cell_length&&(Pz*Pz+Py*Py+Px*Px)<0.0001&&PDGid==-13&&(x*x+y*y<$cell_radius*$cell_radius)) format=asciiExtended

profile filename=profile.txt particle=mu+ zloop=-$cell_start:($cell_start+$cell_length):10 coordinates=centerline

*****************************timentuples***********************************************

do tim 0 2500
  timentuple time_output file=time_output time=$tim format=asciiExtended referenceParticle=1
enddo 
```


</details>

Chose to lower the field after the second 50 micron degrader and so lowered it to -2 MV/m so that the muons lose approximately 0.2 MeV, this was to shift the mean energy to approximately 1 MeV, which looks to have been achieved in the distribution shown for z = 220 mm. 


### z = 100 mm (before the second degrader)

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/26254e4f-2ad0-439f-9ac8-6fb00c5b81a4" />

### z = 120 mm (just after second degrader)

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/8c556654-ea1a-4be2-89c6-a1a6ac1b1a91" />

### z = 220 mm (after -2 MV/m field)

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/8bc279d1-f79b-4da3-b4f3-bcd0d702775b" />

![energy_v_time_log_coded](https://github.com/user-attachments/assets/07309703-5619-4805-a147-da08161fd3d5)

## Between 0.5 and 1.5 MeV

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/c8f17433-17b8-43c9-9c7d-b7858d858c98" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/58790168-400e-43e9-b2e1-dccbc1d02c86" />


## Calculating from stopping power 

## Run one 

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
param -unset E_field_magnitude_back=3
param -unset E_field_magnitude_back2=2

param -unset factor_back=0.5
param -unset position_back=$cell_start+($cell_length*$factor_back)
param -unset field_len_back=$cell_length-($position_back-$cell_start)

# electric field / MV/m
param -unset E_field_magnitude_for=0.024

param -unset factor_for=0.5
param -unset position_for=$cell_start+($cell_length*$factor_for)
param -unset field_len_for=$cell_length-($position_for-$cell_start)

****************************Placing the gas cell*************************************

# define He-4 gas at some density and temperature
material He Z=2 A=$MHe state=g density=$He_density temperature=$He_temp pressure=$Pressure

# creating the gas cell and placing the cell
tubs gas_cell outerRadius=$cell_radius length=$cell_length*0.1 material=He color=0,1,0
place gas_cell z=$cell_start+(($cell_length*0.1)*0.5)

# creating the gas cell and placing the cell
tubs gas_cell_three outerRadius=$cell_radius length=$cell_length*0.1 material=He color=0,1,0
place gas_cell_three z=162

# creating the gas cell and placing the cell
tubs gas_cell_two outerRadius=$cell_radius length=$cell_length*0.5 material=He color=0,0,1
#place gas_cell_two z=764

*******************************Degrader parameters**************************************
* degrader thickness in mm

# in mm
param -unset degrader_thickness=0.80

param -unset degrader2_thickness=0.12

param -unset degrader3_thickness=0.12

# in K
param degrader_temp=298

# defining the degrader and placing the degrader
tubs degrader outerRadius=$cell_radius length=$degrader_thickness material=MYLAR color=1,0,0 
place degrader z=0.9*$cell_start

# defining the degrader and placing the degrader
tubs degrader_three outerRadius=$cell_radius length=$degrader3_thickness material=MYLAR color=1,0,0 
place degrader_three z=111


# defining the degrader and placing the degrader
tubs degrader_two outerRadius=$cell_radius length=$degrader2_thickness material=MYLAR color=1,0,0 
place degrader_two z=513

*****************************Fields****************************************************

************************Electric field*************************************************
# want to have an artifical spike in the electric field at position along the cell

fieldexpr E_backward length=$cell_length*0.1 radius=$cell_radius Ez=-$E_field_magnitude_back

fieldexpr E_backward2 length=$cell_length*0.1 radius=$cell_radius Ez=-$E_field_magnitude_back2

#fieldexpr E_forward length=$cell_start+$cell_length*0.5 radius=$cell_radius Ez=$E_field_magnitude_for 

#place E_forward z=$cell_start*1.2+($cell_length)*0.75
place E_backward z=$cell_start+($cell_length*0.1)/2
place E_backward2 z=162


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
param Ek=4 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-$cell_start sigmaX=5 sigmaY=5 meanMomentum=$P sigmaP=0.02*$P nEvents=10000 particle=mu+

************************Setting up the tuples*****************************************

fieldntuple field file=field z=-10,1010,10 format=ascii

**************************zntuple*****************************************************

zntuple zloop=$cell_start:($cell_start+$cell_length):10 format=asciiExtended

***********************beamlossntuple trace profile***********************************

beamlossntuple $He_density filename=beamloss require=(z>$cell_start&&z<$cell_start+$cell_length&&(Pz*Pz+Py*Py+Px*Px)<0.0001&&PDGid==-13&&(x*x+y*y<$cell_radius*$cell_radius)) format=asciiExtended

profile filename=profile.txt particle=mu+ zloop=-$cell_start:($cell_start+$cell_length):10 coordinates=centerline

*****************************timentuples***********************************************

do tim 0 2500
  timentuple time_output file=time_output time=$tim format=asciiExtended referenceParticle=1
enddo 
```


</details>

<img width="953" height="247" alt="image" src="https://github.com/user-attachments/assets/6987af93-5fcc-43f0-8faa-b8bfada4fa6d" />

* First degrader = 800 microns 
* Second and third degrader = 120 microns 


## z = 120 mm (just after second degrader)

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/ff9ec5f0-e2cb-4730-b705-4ed203ec38b3" />

## z = 220 mm (after -2 MV/m field)

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/8d47f6a3-8bdd-418b-abfa-c2f0f67f27e4" />

## z = 510 mm (just before third degrader)

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/4f0e484d-0b62-4705-ac37-af7befc354d4" />

## z = 520 mm (just after third degrader)

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/35388c7c-a32c-4b1e-b5b1-8b4175053bc7" />

![energy_v_time_log_coded](https://github.com/user-attachments/assets/b69ded27-c89a-4944-a4e0-32e95307c3ca)



<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/862d2580-9bc4-48c5-8afd-4145308773db" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/dc1d395c-85ea-4491-b1f0-e791237da4b6" />

![energy_distr_colour_coded](https://github.com/user-attachments/assets/df4287d0-14db-408b-a88f-aaf6ad66e9d7)


After looking at the run below wanted to see why the distribution for after the degrader has a large spike in the lowest energy bin, and so decided to extend the energy axis to see if there are low energy muons that are stopped. This was because in the second run that had the degrader placed at 213 mm, instead of at 513, with a helium cell after did not have this large bin in the lowest energy bin. After plotting the energy versus time gif with the lower energies shown, can see that there are muons with energy approximately 0.001 eV and below. 

![energy_v_time_log_coded](https://github.com/user-attachments/assets/31a17ae6-b4c0-41d3-be88-9b29a01a682c)


## Run two 

<img width="964" height="250" alt="image" src="https://github.com/user-attachments/assets/5758302b-bdc4-4722-8900-46c4ccac0976" />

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
param -unset E_field_magnitude_back=3
param -unset E_field_magnitude_back2=2

param -unset factor_back=0.5
param -unset position_back=$cell_start+($cell_length*$factor_back)
param -unset field_len_back=$cell_length-($position_back-$cell_start)

# electric field / MV/m
param -unset E_field_magnitude_for=0.024

param -unset factor_for=0.5
param -unset position_for=$cell_start+($cell_length*$factor_for)
param -unset field_len_for=$cell_length-($position_for-$cell_start)

****************************Placing the gas cell*************************************

# define He-4 gas at some density and temperature
material He Z=2 A=$MHe state=g density=$He_density temperature=$He_temp pressure=$Pressure

# creating the gas cell and placing the cell
tubs gas_cell outerRadius=$cell_radius length=$cell_length*0.1 material=He color=0,1,0
place gas_cell z=$cell_start+(($cell_length*0.1)*0.5)

# creating the gas cell and placing the cell
tubs gas_cell_three outerRadius=$cell_radius length=$cell_length*0.1 material=He color=0,1,0
place gas_cell_three z=162

# creating the gas cell and placing the cell
tubs gas_cell_two outerRadius=$cell_radius length=$cell_length*0.1 material=He color=0,0,1
place gas_cell_two z=264

*******************************Degrader parameters**************************************
* degrader thickness in mm

# in mm
param -unset degrader_thickness=0.80

param -unset degrader2_thickness=0.12

param -unset degrader3_thickness=0.12

# in K
param degrader_temp=298

# defining the degrader and placing the degrader
tubs degrader outerRadius=$cell_radius length=$degrader_thickness material=MYLAR color=1,0,0 
place degrader z=0.9*$cell_start

# defining the degrader and placing the degrader
tubs degrader_three outerRadius=$cell_radius length=$degrader3_thickness material=MYLAR color=1,0,0 
place degrader_three z=111


# defining the degrader and placing the degrader
tubs degrader_two outerRadius=$cell_radius length=$degrader2_thickness material=MYLAR color=1,0,0 
place degrader_two z=213

*****************************Fields****************************************************

************************Electric field*************************************************
# want to have an artifical spike in the electric field at position along the cell

fieldexpr E_backward length=$cell_length*0.1 radius=$cell_radius Ez=-$E_field_magnitude_back

fieldexpr E_backward2 length=$cell_length*0.1 radius=$cell_radius Ez=-$E_field_magnitude_back2

#fieldexpr E_forward length=$cell_start+$cell_length*0.1 radius=$cell_radius Ez=$E_field_magnitude_for 

#place E_forward z=262
place E_backward z=$cell_start+($cell_length*0.1)/2
place E_backward2 z=162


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
param Ek=4 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-$cell_start sigmaX=5 sigmaY=5 meanMomentum=$P sigmaP=0.02*$P nEvents=10000 particle=mu+

************************Setting up the tuples*****************************************

fieldntuple field file=field z=-10,1010,10 format=ascii

**************************zntuple*****************************************************

zntuple zloop=$cell_start:($cell_start+$cell_length):10 format=asciiExtended

***********************beamlossntuple trace profile***********************************

beamlossntuple $He_density filename=beamloss require=(z>$cell_start&&z<$cell_start+$cell_length&&(Pz*Pz+Py*Py+Px*Px)<0.0001&&PDGid==-13&&(x*x+y*y<$cell_radius*$cell_radius)) format=asciiExtended

profile filename=profile.txt particle=mu+ zloop=-$cell_start:($cell_start+$cell_length):10 coordinates=centerline

*****************************timentuples***********************************************

do tim 0 2500
  timentuple time_output file=time_output time=$tim format=asciiExtended referenceParticle=1
enddo 

```


</details>

### z = 120 mm (after the second degrader) 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/10802655-8665-41e4-9969-227e1cf4d73c" />

### z = 210 mm (before the third degrader)

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/35a9c1f2-07a8-4fea-b85c-c7759e9dbfdf" />


### z = 220 mm (after the third degrader)

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/07978c75-085d-4174-9958-ede992c41fdd" />

![energy_distr_colour_coded](https://github.com/user-attachments/assets/3279bbe1-b926-402d-9d7c-fbfbe8d85787)


![energy_v_time_log_coded](https://github.com/user-attachments/assets/2908a022-f1da-4eac-980e-a932c80056e6)

After looking at the gif below compared to the previous run can see that the low energy muons that were of the order 0.001 eV and below are no longer present. This may be because of the helium in the cell after the degrader, as muons with this energy would be affected by the helium, and so may be stopped. The number of muons surviving for this run are also lower than 1000 compared to the 3000 surviving in run one, this suggests the low energy muons have been stopped. The average energy is also much higher than previously suggesting only the high energy muons have survived this thickness of degrader. From this can see that the degrader may be too thick. 

![energy_v_time_log_coded](https://github.com/user-attachments/assets/e8649097-643b-427a-8de9-4edfbcf30f27)


<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/b37cc423-e252-42c0-979b-5e001c6b6888" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/f383d016-feb9-433a-bbbd-fe7326872a1d" />

## Run three 

<img width="938" height="217" alt="image" src="https://github.com/user-attachments/assets/dbf6b7bf-f439-43ab-a167-b658fdf0bd5e" />

As shown in the plots above decided to try a thinner degrader, after calculating that want to lose approximately 0.2 MeV for the muons with energies approximately 0.7 MeV as this looked to be the middle energy muons. From this calculated to be approximately 50 microns 

### z = 10 mm (after first degrader)

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/f3213d52-e5aa-4669-a935-6973435c0c91" />

### z = 120 mm (after second degrader)

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/753640af-827d-4195-9409-263fd32b9e8e" />

### z = 220 mm (after third degrader)

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/c43864fb-f8b8-4469-9db8-0179cf6b6983" />

### z = 320 mm (end of third cell)

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/d3b2f684-d405-45df-a970-8dca86233fff" />


### Number of muons and average energy 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/f3761839-d5ce-46a0-b354-269760d9ecb8" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/e36c3727-7446-42db-868e-bd12c7f734a7" />




