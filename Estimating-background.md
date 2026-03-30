## Estimating background 
### How many muons lost in each part of the cell

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/cfdbeb08-701a-48d1-9c11-8e0adb9619a7" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/e38fbe91-1d5b-45db-b095-a89eccd7eb05" />

### Method one 

* Estimating the number of decays by using the counts in beamlossntuples
* Using different beamlossntuples for different parts of the system
* Beamloss for : in degrader, cell, lead, walls and all loss
* To find the number of muons lost use python script to find the number of counts these were then plotted in the histogram above

```

beamlossntuple beamlossincell filename=beamlossincell require=(z>$cell_start&&z<$cell_start+$cell_length&&PDGid==-13&&(x*x+y*y<$cell_radius*$cell_radius)) format=asciiExtended

beamlossntuple beamlossinwalls filename=beamlossinwalls require=(z>$cell_start&&z<$cell_start+$cell_length&&PDGid==-13&&(x*x+y*y>$cell_radius*$cell_radius)&&(x*x+y*y<23.8**2)) format=asciiExtended

beamlossntuple in_degrader filename=in_degrader require=(z<$cell_start&&z>$cell_start*0.7&&PDGid==-13&&(x*x+y*y<23.8**2)) format=asciiExtended

beamlossntuple in_lead filename=in_lead require=(PDGid==-13&&(x*x+y*y<23.8**2)&&z<143&&z>140) format=asciiExtended

beamlossntuple all_loss filename=all_loss require=(PDGid==-13) format=asciiExtended

```
<details>

<summary>input.g4bl</summary>

```
physics muCool list=0 
#physics QGSP_BERT

trackcuts keep=mu+,e+ maxTime=1e+9 steppingVerbose=1

trace positrontrace filename=positrontrace require=(PDGid==-11) nTrace=1000 oneNTuple=1 format=asciiExtended 

param epsMax=1e-3

**********************************Parameters******************************************

************************************Gas cell*******************************************
* cell dimensions in mm defined, and He-4 gas parameters defined

# how far from the start of the world the gas cell will begin
param cell_start=10.0

# length and radius dimensions
param -unset cell_length=130.0
param -unset cell_radius=12.0

# Gas constant cm3*atm/K/mol
param R=82.056

# mass and temperature of He-4
param MHe=4.002602
param He_temp=290

# mbar, converted to atm 
param -unset Pressure=100/1013 
param He_density=($Pressure*$MHe)/($R*$He_temp)

*****************************Fields*************************************************

***************************Cell walls************************************************

material peek density=1.32 C,0.559 H,0.353 O,0.088

tubs outer_peek outerRadius=23.8 innerRadius=17.8 length=$cell_length material=peek color=1,0,0

tubs inner_peek outerRadius=16.1 innerRadius=12.1 length=$cell_length material=peek color=0,1,0

place outer_peek z=$cell_start+($cell_length*0.5)
place inner_peek z=$cell_start+($cell_length*0.5)

material ptfe density=2.2 C,0.333 F,0.667 

tubs plastic outerRadius=17.7 innerRadius=16.2 length=$cell_length material=ptfe color=0,0,1

place plastic z=$cell_start+($cell_length*0.5)

****************************Placing the gas cell*************************************

# define He-4 gas at some density and temperature
material He Z=2 A=$MHe state=g density=$He_density temperature=$He_temp pressure=$Pressure

# creating the gas cell and placing the cell
tubs gas_cell outerRadius=$cell_radius length=$cell_length material=He color=1,1,0

place gas_cell z=$cell_start+($cell_length*0.5)

*******************************Degrader parameters**************************************
# degrader thickness in mm

# in mm
param -unset mylar_thickness=0.7

# defining the degrader and placing the degrader
tubs mylar outerRadius=24 length=$mylar_thickness material=MYLAR color=1,0,0 

place mylar z=0.8*$cell_start

param -unset al_thickness=0.2

# defining the degrader and placing the degrader
tubs aluminium outerRadius=24 length=$al_thickness material=Al color=0,0,1 

place aluminium z=0.9*$cell_start

param -unset pb_thickness=20

tubs lead outerRadius=24 length=$pb_thickness material=Pb color=0,1,0 

place lead z=2+($cell_start+$cell_length)+($pb_thickness*0.5)

tubs lead_hat outerRadius=31 innerRadius=26 length=30 material=Pb color=0,0,1

place lead_hat z=$cell_start+100+(30*0.5)

tubs lead_hat_front outerRadius=31 innerRadius=26 length=40 material=Pb color=0,0,1

place lead_hat_front z=$cell_start+(40*0.5)

********************************Detectors**********************************************
# detectors where the cell walls are so can calculate the background from each 
# And two of hifi detectors at the start and end of the cell 

virtualdetector Det innerRadius=32 radius=109 length=5 format=ascii color=1,0,1 require=(PDGid==-11)

place Det z=$cell_start-4.5 rename=Det#
place Det z=($cell_length+$cell_start)+4.5 rename=Det#

*****************************Fields****************************************************

************************Electric field*************************************************

*****************************Magnetic field********************************************

fieldmap HIFImap filename=HIFI_2D_symm.BLFieldMap

# field lines shown in visualisation
fieldlines exit=1 center=0,0,$cell_start nLines=100

place HIFImap z=($cell_start+$cell_length/2) current=5

********************************Setting up the beam************************************

# mean momentum value chosen for Gaussian beam
param Ek=4 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-$cell_start sigmaX=5 sigmaY=5 meanMomentum=$P sigmaP=0.02*$P nEvents=100000 particle=mu+

************************Setting up the tuples*****************************************

fieldntuple field file=field z=-10,1010,1 format=ascii

**************************zntuple*****************************************************

zntuple zloop=-$cell_start:($cell_start*2+$cell_length):10 format=asciiExtended require=(PDGid==-13&&(x*x+y*y<$cell_radius*$cell_radius))

***********************beamlossntuple trace profile***********************************

beamlossntuple beamlossincell filename=beamlossincell require=(z>$cell_start&&z<$cell_start+$cell_length&&PDGid==-13&&(x*x+y*y<$cell_radius*$cell_radius)) format=asciiExtended

beamlossntuple beamlossinwalls filename=beamlossinwalls require=(z>$cell_start&&z<$cell_start+$cell_length&&PDGid==-13&&(x*x+y*y>$cell_radius*$cell_radius)&&(x*x+y*y<23.8**2)) format=asciiExtended

beamlossntuple in_degrader filename=in_degrader require=(z<$cell_start&&z>$cell_start*0.7&&PDGid==-13&&(x*x+y*y<23.8**2)) format=asciiExtended

beamlossntuple in_lead filename=in_lead require=(PDGid==-13&&(x*x+y*y<23.8**2)&&z<143&&z>140) format=asciiExtended

beamlossntuple all_loss filename=all_loss require=(PDGid==-13) format=asciiExtended

profile filename=profile.txt particle=mu+ zloop=-$cell_start:($cell_start*2+$cell_length):10 coordinates=centerline

******************************newparticlentuple****************************************

newparticlentuple positrons filename=positrons require=(PDGid==-11) format=asciiExtended

*****************************timentuples***********************************************

do tim 0 2000
  timentuple time_output file=time_output time=$tim format=asciiExtended require=(PDGid==-13&&(x*x+y*y<$cell_radius*$cell_radius)) referenceParticle=1
enddo 


```

</details>

<details>

<summary>counts_muons_lost.py</summary>

```python
import numpy as np 

filename = 'muon_counts_loss.txt'
with open(filename, 'a') as f:
	f.write('# N' + '\n')
f.close()

beamloss = 'beamlossincell.txt'

x,y,z,Px,Py,Pz,t,PDGid,EventID,TrackID,ParentID,Weight,Bx,By,Bz,Ex,Ey,Ez,ProperTime,PathLength,PolX,PolY,PolZ,InitX,InitY,InitZ,InitT,InitKE= np.loadtxt(beamloss, unpack=True)

N = len(x)

with open(filename, 'a') as f:
	f.write(str(beamloss) + ' ' + str(N) + '\n')
f.close()

beamloss = 'in_degrader.txt'

x,y,z,Px,Py,Pz,t,PDGid,EventID,TrackID,ParentID,Weight,Bx,By,Bz,Ex,Ey,Ez,ProperTime,PathLength,PolX,PolY,PolZ,InitX,InitY,InitZ,InitT,InitKE= np.loadtxt(beamloss, unpack=True)

N = len(x)

with open(filename, 'a') as f:
	f.write(str(beamloss) + ' ' + str(N) + '\n')
f.close()

beamloss = 'beamlossinwalls.txt'

x,y,z,Px,Py,Pz,t,PDGid,EventID,TrackID,ParentID,Weight,Bx,By,Bz,Ex,Ey,Ez,ProperTime,PathLength,PolX,PolY,PolZ,InitX,InitY,InitZ,InitT,InitKE= np.loadtxt(beamloss, unpack=True)

N = len(x)

with open(filename, 'a') as f:
	f.write(str(beamloss) + ' ' + str(N) + '\n')
f.close()

beamloss = 'in_lead.txt'

x,y,z,Px,Py,Pz,t,PDGid,EventID,TrackID,ParentID,Weight,Bx,By,Bz,Ex,Ey,Ez,ProperTime,PathLength,PolX,PolY,PolZ,InitX,InitY,InitZ,InitT,InitKE= np.loadtxt(beamloss, unpack=True)

N = len(x)

with open(filename, 'a') as f:
	f.write(str(beamloss) + ' ' + str(N) + '\n')
f.close()

beamloss = 'all_loss.txt'

x,y,z,Px,Py,Pz,t,PDGid,EventID,TrackID,ParentID,Weight,Bx,By,Bz,Ex,Ey,Ez,ProperTime,PathLength,PolX,PolY,PolZ,InitX,InitY,InitZ,InitT,InitKE= np.loadtxt(beamloss, unpack=True)

N = len(x)

with open(filename, 'a') as f:
	f.write(str(beamloss) + ' ' + str(N) + '\n')
f.close()

```


</details>


### Method two 

* Estimating the number of muons lost where by finding number of positrons that appear in different parts of the cell 
* Using the newparticlentuple

```
newparticlentuple positrons filename=positrons require=(PDGid==-11) format=asciiExtended

newparticlentuple positronsincell filename=positronsincell require=(z>$cell_start&&z<$cell_start+$cell_length&&PDGid==-11&&(x*x+y*y<$cell_radius*$cell_radius)) format=asciiExtended

newparticlentuple positronsinwalls filename=positronsinwalls require=(z>$cell_start&&z<$cell_start+$cell_length&&PDGid==-11&&(x*x+y*y>$cell_radius*$cell_radius)&&(x*x+y*y<23.8**2)) format=asciiExtended

newparticlentuple positrondegrader filename=positrondegrader require=(z<$cell_start&&z>$cell_start*0.7&&PDGid==-11&&(x*x+y*y<23.8**2)) format=asciiExtended

newparticlentuple positroninlead filename=positroninlead require=(PDGid==-11&&(x*x+y*y<23.8**2)&&z<143&&z>140) format=asciiExtended

```
