## Why can't simulate the experiment in one simulation 

In the muCool code a muon with less than 1 keV energy will not stop in a material that isn't helium because they are given an infinite mean free path. This means in the layout of the experiment, shown below, the muons would not top in the end electrode. This meant that the low energy muons would continue in the simulation and decay in the wrong place. This was meant the positrons produced by these muons would not be detected on the virtual detectors, and so the asymmetry as a function of time would not be accurate. 


<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/de022273-257c-44b4-9f9a-899c5a3a5b93" />

## Method used to simulate the experiment 

Below describes the method developed to carry out this simulation : 

1. Run input file using muCool physics list only tracking the muons but with decay and spin tracking turned on. This was because a lot of the muons would get an energy of Nan which meant that the simulation did not know how to decay a muon with this energy, this would then crash the simulation. To avoid this did not track positrons.  
2. Run python script to use the beamlossntuple to produce the beam file. In the script the entries with NaN values are removed and the entries with a z value outside the cell is moved back to where it should be. This is dependent on whether have simulated the forward or backward field. 
3. Run the beam file created with high energy BERT physics list and track positrons this time. No electric field is simulated because do not want to move the muons because is meant to be stopped. 
4. Remove the low energy positrons, there is brass in front of the detectors but it looked like there still were low energy positrons making it through. To ensure they don't contribute to the asymmetry values use awk function. 

### Example input file for the experiment 

<details>

<summary>input_initial_sim.g4bl</summary>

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
param -unset mylar_thickness=0.7

# defining the degrader and placing the degrader
tubs mylar outerRadius=30 length=$mylar_thickness material=MYLAR color=1,0,0 

place mylar z=-$cell_length*1.02

param -unset al_thickness=0.2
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

place HIFImap z=($cell_start+$cell_length/2) current=5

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

<details>
<summary>high_energy_sim.g4bl</summary>

```
#physics muCool list=0 spinTracking=1
physics QGSP_BERT spinTracking=1

trackcuts keep=mu+,e+ maxTime=1e+9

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
param -unset mylar_thickness=0.7

# defining the degrader and placing the degrader
tubs mylar outerRadius=30 length=$mylar_thickness material=MYLAR color=1,0,0 

place mylar z=-$cell_length*1.02

param -unset al_thickness=0.2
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

virtualdetector Det innerRadius=32 radius=109 length=5 format=asciiExtended color=1,0,1 require=(PDGid==-11)

place Det z=-74.5 rename=Det#
place Brass_degrader z=-69.49

place Det z=74.5 rename=Det#
place Brass_degrader z=69.49

*****************************Fields****************************************************

************************Electric field*************************************************

*****************************Magnetic field********************************************

fieldmap HIFImap filename=HIFI_2D_symm.BLFieldMap

# field lines shown in visualisation
fieldlines exit=1 center=0,0,$cell_start nLines=100

place HIFImap z=($cell_start+$cell_length/2) current=5

********************************Setting up the beam************************************

beam ASCII file=beam.txt

************************Setting up the tuples*****************************************

fieldntuple field file=field z=--80,150,1 format=ascii

**************************zntuple*****************************************************

zntuple zloop=-80:150:10 format=asciiExtended require=(PDGid==-13)

***********************beamlossntuple trace profile***********************************

beamlossntuple all_loss filename=all_loss require=(PDGid==-13) format=asciiExtended

profile filename=profile.txt particle=mu+ zloop=-$cell_start:($cell_start*2+$cell_length):10 coordinates=centerline

******************************newparticlentuple****************************************

*****************************timentuples***********************************************


```

</details>

### Bash script to remove low energy positrons

```bash

awk '$28 > 26' Det1.txt > Det1_remove_le.txt

awk '$28 > 26' Det2.txt > Det2_remove_le.txt

```
### Python script to remove Nan and produce the beamfile

This python script aims to take the beamloss file to create beam file for the experiment. This was done by first creating the two files the beam.txt and nan_outside.txt files. Then loading in the beamlossntuple, all_loss.txt, calculate the number of muons that made it past the end electrode, this so the correct number of samples is put into the x and y distribution that is imposed on the muons that made it past the electrode. This is because the muons spread out after leaving the electrode and wandering in the simulation. The i and j variables are counter variables. 

```python

filename = 'all_loss.txt'
x,y,z,Px,Py,Pz,t,PDGid,EventID,TrackID,ParentID,Weight,Bx,By,Bz,Ex,Ey,Ez,ProperTime,PathLength,PolX,PolY,PolZ,InitX,InitY,InitZ,InitT,InitKE = np.loadtxt(filename, unpack=True)

N = (z > 0.25).sum()

mean = 0
sigma = 5

samples = N

x_dist = np.random.normal(mean, sigma, samples)
y_dist = np.random.normal(mean, sigma, samples)

j = 0 
k = 0 

```

Next is where the files are written using a for loop with nested if statements, this is to make sure that the write entries are written to the correct file. The if statement separates the entries out by whether they have a Nan entries, if Nan entries are found the values are written to the Nan file. But if there are no Nan then the entries are separated by whether they are still in the cell or not. If the muon left the cell then the xy distribution is imposed on the muons. These entries are written to the beam file. 

```python
for i in range(0, len(Px), 1):


	if np.isnan(Px[i]) or np.isnan(Py[i]) or np.isnan(Pz[i]) or np.isnan(t[i]) or np.isnan(x[i]) or np.isnan(y[i]) or np.isnan(z[i]) :
		print('got one')
		with open('nan_outside.txt', 'a') as g:
			g.write(str(x[i]) + ' ' + str(y[i]) + ' ' + str(z[i]) + ' ' + str(Px[i]) + ' ' + str(Py[i]) + ' ' + str(Pz[i]) + ' ' + str(t[i]) +  ' ' + str(PDGid[i]) + ' ' + str(EventID[i]) + ' ' + str(TrackID[i]) + ' ' + str(ParentID[i])+ ' ' + str(Weight[i]) + ' ' + str(Bx[i]) + ' ' + str(By[i]) + ' ' + str(Bz[i]) + ' ' + str(Ex[i]) + ' ' + str(Ey[i]) + ' ' + str(Ez[i]) + ' ' + str(ProperTime[i]) + ' ' + str(PathLength[i]) + ' ' + str(PolX[i]) + ' ' + str(PolY[i]) + ' ' + str(PolZ[i]) + ' ' + str(InitX[i]) + ' ' + str(InitY[i]) + ' ' + str(InitZ[i]) + ' ' + str(InitT[i]) + ' ' + str(InitKE[i]) + '\n')
	else:
		if z[i] > 0.25 :
			z[i] = 0.25
			with open('beam.txt', 'a') as f:
				f.write(str(x_dist[j]) + ' ' + str(y_dist[j]) + ' ' + str(z[i]) + ' ' + str(Px[i]) + ' ' + str(Py[i]) + ' ' + str(Pz[i]) + ' ' + str(t[i]) +  ' ' + str(PDGid[i]) + ' ' + str(EventID[i]) + ' ' + str(TrackID[i]) + ' ' + str(ParentID[i])+ ' ' + str(Weight[i]) + ' ' + str(Bx[i]) + ' ' + str(By[i]) + ' ' + str(Bz[i]) + ' ' + str(Ex[i]) + ' ' + str(Ey[i]) + ' ' + str(Ez[i]) + ' ' + str(ProperTime[i]) + ' ' + str(PathLength[i]) + ' ' + str(PolX[i]) + ' ' + str(PolY[i]) + ' ' + str(PolZ[i]) + ' ' + str(InitX[i]) + ' ' + str(InitY[i]) + ' ' + str(InitZ[i]) + ' ' + str(InitT[i]) + ' ' + str(InitKE[i]) + '\n')
			j = j + 1
		else :
			with open('beam.txt', 'a') as f:
				f.write(str(x[i]) + ' ' + str(y[i]) + ' ' + str(z[i]) + ' ' + str(Px[i]) + ' ' + str(Py[i]) + ' ' + str(Pz[i]) + ' ' + str(t[i]) +  ' ' + str(PDGid[i]) + ' ' + str(EventID[i]) + ' ' + str(TrackID[i]) + ' ' + str(ParentID[i])+ ' ' + str(Weight[i]) + ' ' + str(Bx[i]) + ' ' + str(By[i]) + ' ' + str(Bz[i]) + ' ' + str(Ex[i]) + ' ' + str(Ey[i]) + ' ' + str(Ez[i]) + ' ' + str(ProperTime[i]) + ' ' + str(PathLength[i]) + ' ' + str(PolX[i]) + ' ' + str(PolY[i]) + ' ' + str(PolZ[i]) + ' ' + str(InitX[i]) + ' ' + str(InitY[i]) + ' ' + str(InitZ[i]) + ' ' + str(InitT[i]) + ' ' + str(InitKE[i]) + '\n')

f.close()
g.close()

```

<details>
<summary>make_beam_file_distribution.py</summary>


```python

import numpy as np 

with open('beam.txt', 'a') as f:
		f.write('#x' + ' ' + 'y' + ' ' + 'z' + ' ' + 'Px' + ' ' + 'Py' + ' ' + 'Pz' + ' ' + 't' +  ' ' + 'PDGid' + ' ' + 'EventNum' + ' ' + 'TRACKID' + ' ' + 'Parent' + ' ' + 'Weight' +  ' ' + 'Bx' + ' ' + 'By' + ' ' +  'Bz' + ' ' + 'Ex' + ' ' + 'Ey' + ' ' + 'Ez' + ' ' + 'ProperTime' + ' ' + 'PathLength' + ' ' + 'PolX' + ' ' + 'PolY' + ' ' + 'PolZ'  + ' ' + 'InitX' + ' ' + 'InitY' + ' ' + 'InitZ' + ' ' + 'InitT' + ' ' + 'InitKE' + '\r\n')

f.close()

with open('nan_outside.txt', 'a') as f:
		f.write('#x' + ' ' + 'y' + ' ' + 'z' + ' ' + 'Px' + ' ' + 'Py' + ' ' + 'Pz' + ' ' + 't' +  ' ' + 'PDGid' + ' ' + 'EventNum' + ' ' + 'TRACKID' + ' ' + 'Parent' + ' ' + 'Weight' +  ' ' + 'Bx' + ' ' + 'By' + ' ' +  'Bz' + ' ' + 'Ex' + ' ' + 'Ey' + ' ' + 'Ez' + ' ' + 'ProperTime' + ' ' + 'PathLength' + ' ' + 'PolX' + ' ' + 'PolY' + ' ' + 'PolZ'  + ' ' + 'InitX' + ' ' + 'InitY' + ' ' + 'InitZ' + ' ' + 'InitT' + ' ' + 'InitKE' + '\r\n')

f.close()

filename = 'all_loss.txt'
x,y,z,Px,Py,Pz,t,PDGid,EventID,TrackID,ParentID,Weight,Bx,By,Bz,Ex,Ey,Ez,ProperTime,PathLength,PolX,PolY,PolZ,InitX,InitY,InitZ,InitT,InitKE = np.loadtxt(filename, unpack=True)

N = (z > 0.25).sum()


mean = 0
sigma = 5

samples = N

x_dist = np.random.normal(mean, sigma, samples)
y_dist = np.random.normal(mean, sigma, samples)

j = 0 
k = 0 


for i in range(0, len(Px), 1):


	if np.isnan(Px[i]) or np.isnan(Py[i]) or np.isnan(Pz[i]) or np.isnan(t[i]) or np.isnan(x[i]) or np.isnan(y[i]) or np.isnan(z[i]) :
		print('got one')
		with open('nan_outside.txt', 'a') as g:
			g.write(str(x[i]) + ' ' + str(y[i]) + ' ' + str(z[i]) + ' ' + str(Px[i]) + ' ' + str(Py[i]) + ' ' + str(Pz[i]) + ' ' + str(t[i]) +  ' ' + str(PDGid[i]) + ' ' + str(EventID[i]) + ' ' + str(TrackID[i]) + ' ' + str(ParentID[i])+ ' ' + str(Weight[i]) + ' ' + str(Bx[i]) + ' ' + str(By[i]) + ' ' + str(Bz[i]) + ' ' + str(Ex[i]) + ' ' + str(Ey[i]) + ' ' + str(Ez[i]) + ' ' + str(ProperTime[i]) + ' ' + str(PathLength[i]) + ' ' + str(PolX[i]) + ' ' + str(PolY[i]) + ' ' + str(PolZ[i]) + ' ' + str(InitX[i]) + ' ' + str(InitY[i]) + ' ' + str(InitZ[i]) + ' ' + str(InitT[i]) + ' ' + str(InitKE[i]) + '\n')
	else:
		if z[i] > 0.25 :
			z[i] = 0.25
			with open('beam.txt', 'a') as f:
				f.write(str(x_dist[j]) + ' ' + str(y_dist[j]) + ' ' + str(z[i]) + ' ' + str(Px[i]) + ' ' + str(Py[i]) + ' ' + str(Pz[i]) + ' ' + str(t[i]) +  ' ' + str(PDGid[i]) + ' ' + str(EventID[i]) + ' ' + str(TrackID[i]) + ' ' + str(ParentID[i])+ ' ' + str(Weight[i]) + ' ' + str(Bx[i]) + ' ' + str(By[i]) + ' ' + str(Bz[i]) + ' ' + str(Ex[i]) + ' ' + str(Ey[i]) + ' ' + str(Ez[i]) + ' ' + str(ProperTime[i]) + ' ' + str(PathLength[i]) + ' ' + str(PolX[i]) + ' ' + str(PolY[i]) + ' ' + str(PolZ[i]) + ' ' + str(InitX[i]) + ' ' + str(InitY[i]) + ' ' + str(InitZ[i]) + ' ' + str(InitT[i]) + ' ' + str(InitKE[i]) + '\n')
			j = j + 1
		else :
			with open('beam.txt', 'a') as f:
				f.write(str(x[i]) + ' ' + str(y[i]) + ' ' + str(z[i]) + ' ' + str(Px[i]) + ' ' + str(Py[i]) + ' ' + str(Pz[i]) + ' ' + str(t[i]) +  ' ' + str(PDGid[i]) + ' ' + str(EventID[i]) + ' ' + str(TrackID[i]) + ' ' + str(ParentID[i])+ ' ' + str(Weight[i]) + ' ' + str(Bx[i]) + ' ' + str(By[i]) + ' ' + str(Bz[i]) + ' ' + str(Ex[i]) + ' ' + str(Ey[i]) + ' ' + str(Ez[i]) + ' ' + str(ProperTime[i]) + ' ' + str(PathLength[i]) + ' ' + str(PolX[i]) + ' ' + str(PolY[i]) + ' ' + str(PolZ[i]) + ' ' + str(InitX[i]) + ' ' + str(InitY[i]) + ' ' + str(InitZ[i]) + ' ' + str(InitT[i]) + ' ' + str(InitKE[i]) + '\n')

f.close()
g.close()

```

</details>

## Plotting the asymmetry plots 

