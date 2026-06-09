## Sampling magnetic fields 

* Below shows the experimental set up and want to check how important the magnetic field is to forming the low energy swarm 

<img width="396" height="288" alt="image" src="https://github.com/user-attachments/assets/de022273-257c-44b4-9f9a-899c5a3a5b93" />

* In case the magnet cannot get to 5 T will look at the relevance of the size of the magnetic field 
* Using the bash script below to sample different B fields 
* Ran with and without the E-field to see how the magnetic field impacts the efficiency of the production of muons less than 500 eV caused by frictional cooling regime 

<details>

<summary>sample_B_fields.sh</summary>


```bash

B_field="1 2 2.5 3 3.5 4 4.5 5"

for B in $B_field
do 

   mkdir $B

   cp input.g4bl ./$B
   cp HIFI_2D_symm.BLFieldMap ./$B
   
   cd $B

    # prints which thickness the simulation is being run with 
   echo "Running simulation start field = "$B "T"

   # runs simulation in the correct thickness directory
   apptainer run --app g4blmpi ~/g4blmpi_muoncooling_20250821.sif 16 input.g4bl current_val=$B > g4_out

   bash ~/bash/low_energy_muons.sh

   # move to previous directory   
   cd ..

done 


```

</details>

<details>

<summary>input.g4bl</summary>


```
physics muCool list=0 spinTracking=1
#physics QGSP_BERT

trackcuts keep=mu+ maxTime=1e+9 steppingVerbose=1

param epsMax=1e-3

# Gas constant cm3*atm/K/mol
param R=82.056

# mass and temperature of He-4
param MHe=4.002602
param He_temp=290

# mbar, converted to atm 
param -unset Pressure=100/1013 
param He_density=($Pressure*$MHe)/($R*$He_temp)

# define He-4 gas at some density and temperature
material He Z=2 A=$MHe state=g density=$He_density temperature=$He_temp pressure=$Pressure

param worldMaterial=He 

**********************************Parameters******************************************

************************************Gas cell*******************************************
* cell dimensions in mm defined, and He-4 gas parameters defined

# how far from the start of the world the gas cell will begin
param cell_start=10.0

# length and radius dimensions
param -unset cell_length=40.0
param -unset cell_radius=30.0

*****************************Fields*************************************************

***************************Cell walls************************************************

****************************Placing the gas cell*************************************

*******************************Degrader parameters**************************************
# degrader thickness in mm

# in mm
param -unset mylar_thickness=0.98

# defining the degrader and placing the degrader
tubs mylar outerRadius=30 length=$mylar_thickness material=MYLAR color=1,0,0 

place mylar z=-$cell_length*1.02

param -unset al_thickness=0.0137
param -unset al_thickness_thicker=0.5

# defining the degrader and placing the degrader
tubs aluminium outerRadius=30 length=$al_thickness material=Al color=0,0,1 
tubs aluminium_end outerRadius=30 length=$al_thickness_thicker material=Al color=0,0,1 

place aluminium z=-$cell_length

place aluminium_end z=0

********************************Detectors**********************************************
# detectors where the cell walls are so can calculate the background from each 
# And two of hifi detectors at the start and end of the cell 

tubs Brass_degrader innerRadius=32 radius=109 length=5 material=BRASS color=1,1,1

virtualdetector Det innerRadius=32 radius=109 length=5 format=ascii color=1,0,1 require=(PDGid==-11)

place Det z=-74.5 rename=Det#
place Brass_degrader z=-69.49

place Det z=74.5 rename=Det#
place Brass_degrader z=69.49

*****************************Fields****************************************************

************************Electric field*************************************************

# electric field / MV/m
param -unset E_field_magnitude=0.08

************************Electric field*************************************************

fieldexpr E_forward length=$cell_length-3 radius=$cell_radius Ez=$E_field_magnitude 

place E_forward z=-20.5

*****************************Magnetic field********************************************

fieldmap HIFImap filename=HIFI_2D_symm.BLFieldMap

# field lines shown in visualisation
fieldlines exit=1 center=0,0,$cell_start nLines=100

param -unset current_val=5

place HIFImap z=($cell_start+$cell_length/2) current=$current_val

********************************Setting up the beam************************************

# mean momentum value chosen for Gaussian beam
param Ek=4 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-80 sigmaX=5 sigmaY=5 meanMomentum=$P sigmaP=0.02*$P nEvents=10e6 particle=mu+ polarization=0,0,1

************************Setting up the tuples*****************************************

fieldntuple field file=field z=-10,1010,1 format=ascii

**************************zntuple*****************************************************

zntuple zloop=-80:150:10 format=asciiExtended require=(PDGid==-13)

***********************beamlossntuple trace profile***********************************

beamlossntuple all_loss filename=all_loss require=(PDGid==-13) format=asciiExtended

profile filename=profile.txt particle=mu+ zloop=-$cell_start:($cell_start*2+$cell_length):10 coordinates=centerline

******************************newparticlentuple****************************************

*****************************timentuples***********************************************

```

</details>

## Comparing the beam spots for each field 
* To compare the beam spots for each of the fields have produced two plots. One is the 2D histogram of x versus y, and the other is the scatter plot of x versus y
* Each of the beam spots initially are taken from the z position z = - 10 mm 

### 2D histograms 

* Due to the large amount of muons used in the simulation (10 million) it was hard to see the muons further out in the beam spot 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/8885348d-bb10-48ed-a79f-84f4b49e74c6" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/01d20aa9-118b-4a6d-b741-da8ed7e299e1" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/e13069b7-5301-45f6-b0e6-413fa65b865a" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/ca54cb81-43ac-4771-9489-64f8bc01c48e" />

### Scatter plots 

* As expected the beam spot looks to get smaller as the magnetic field is increased 
* 2 T looks to have a radius larger than the degrader (30 mm)

<img width="1007" height="688" alt="image" src="https://github.com/user-attachments/assets/4de0e57c-85ec-4a79-9155-874e2a8afa13" />

* Plotted the scatter plots with the distributions for both directions below to see how significant the muons at a radius greater than 30 mm are 
* From the distributions the majority of muons are in the middle of the beam spot 

<img width="794" height="766" alt="image" src="https://github.com/user-attachments/assets/eac49a71-ee73-4f49-ad4e-66bc437fdf76" />

### Looking along the gas cell 

* Wanted to see how the beam spot changed through the cell 
* Wanted to see check magnetic field values such as 2.5 and 3.5 T

<img width="1007" height="688" alt="image" src="https://github.com/user-attachments/assets/5a84989e-c025-4804-9ac3-7f69d38c7b85" />
<img width="1007" height="688" alt="image" src="https://github.com/user-attachments/assets/a4438dde-f339-4634-b9d9-94bd3842aadf" />
<img width="1007" height="688" alt="image" src="https://github.com/user-attachments/assets/cee15c2e-fef2-419e-ba83-1e4ab876a174" />
<img width="1007" height="688" alt="image" src="https://github.com/user-attachments/assets/a9b52d96-0d98-405d-8ca9-ebebe8677051" />
<img width="1007" height="688" alt="image" src="https://github.com/user-attachments/assets/005fa585-0732-42be-91a8-285db6eb0a8a" />

### Looking at scatter plots at the end electrode 

* Noticed that at the end electrode something strange is happening to the beam spot 
* Can see the muons that are greater than the radius of the degrader and there seems to be some in the middle of the circle, these are most likely muons with energy less than 1 keV that muCool is wrongly letting through the electrode. 
 
<img width="1007" height="688" alt="image" src="https://github.com/user-attachments/assets/abd11e7d-a1ee-4bc9-8146-b44d65fbab8e" />


* Used 2 T because it looked to have the most in the plot to make the beam spot with distributions plot shown below 
* Looks to be much less muons compared to before the degrader, and suggests there are similar amounts in the three regions
* Looking at the energy distribution there are two peaks in the distribution, at approximately 1 MeV and a few 100 eV 

<img width="804" height="758" alt="image" src="https://github.com/user-attachments/assets/abddcc2e-42f3-4a80-80de-95102a9dcac9" />

* To check where the energies in the energy distribution were in the beam spot plotted the beam spot and colour coded by the energy of the muons 
* Can see the higher energy peak are the outer muons and the low energy muons are in the middle of the spot 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/1a0f14ed-31df-4096-9ba4-68c21781b3b3" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/59aab26d-d6d4-472d-9a32-fa1f746c2cea" />

## Checking efficiency 

* Looked at the muons less than 500 eV to check the efficiency, by looking at the number with a unique eventID. These values were taken from the z = -10 mm zntuple
* From the plot below the efficiency looks to be similar for each magnetic field and doesn't change despite the increased radius of the beam spot for the lower magnetic field 
* There are two peaks at 2.5 and 4 T 
* Next plot shows the percentage of muons that are above 1 keV at z = 0 mm, this is to try and see how many muons are left because they lie outside the electrode and so do not get stopped by the electrode. Chose 1 keV because muCool allows the muons below 1 keV to carry on. 
* The percentage below 1 keV is very low suggests that the majority have the desired beam spot size

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/272467d1-c4f1-4966-8a4c-3d4c41f4f021" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/b43ab88e-df97-4f9f-bbb7-584e48ecc723" />

