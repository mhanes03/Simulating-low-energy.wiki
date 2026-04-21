## Asymmetry 

To calculate asymmetry used the equation shown below, in the python script 

$A\left(t\right) = \frac{N_{F} - \alpha N_{B}}{N_{F} + \alpha N_{B}}$

```python
import numpy as np 
import matplotlib.pyplot as plt

Det1 = '../no-efield/Det1.txt'
Det2 = '../no-efield/Det2.txt'

x,y,z,Px,Py,Pz,t_1,PDGid,EventID,TrackID,ParentID,Weight = np.loadtxt(Det1, unpack=True)
x,y,z,Px,Py,Pz,t_2,PDGid,EventID,TrackID,ParentID,Weight = np.loadtxt(Det2, unpack=True)

bins = np.arange(0,3000,100)
N_F, bin_edges = np.histogram(t_1,bins)
N_B, bin_edges = np.histogram(t_2,bins)

#print(N_F, N_B, bin_edges, bin_edges)

alpha = 1
A_noefield = (N_F - (alpha*N_B))/(N_F + (alpha*N_B))

#print(A)

plt.xlim(0,3000)
plt.xlabel("t (ns)")
plt.ylabel("A(t)")
plt.plot(bin_edges[:-1],A_noefield, color='tab:red', label='No E-field')

#plt.hist(t_1,bins=25)
#plt.hist(t_2,bins=25)

plt.legend()
plt.show()

```

* The asymmetry calculated is used often and so changed the code so that the asymmetry calculation is a function that can be called 


```python

def asymmetry(det1_t, det2_t, start, end, step, alpha):
    # Calculates the asymmetry, inputs are the time arrays from two detectors, bins array params and alpha value
    bins = np.arange(start,end,step)
    N_F, bin_edges = np.histogram(det1_t,bins)
    N_B, bin_edges = np.histogram(det2_t,bins)
    A = (N_F - (alpha*N_B))/(N_F + (alpha*N_B))
    
    return A, bin_edges
    
```


## Comparing no E-field and different fields 

* To see the difference in the asymmetry between the simulations, calculated the asymmetry for both positive field and no field 
* Then created a sub plot for different number of bins between 0 and 3000 ns 
* For this was done for 100,000 events first for 0.125 MV/m and no field and then 1e6 

### 0.125 MV/m 

<img width="787" height="806" alt="image" src="https://github.com/user-attachments/assets/4aa41eee-80d8-4f9e-8575-b457611e9ef9" />
<img width="787" height="806" alt="image" src="https://github.com/user-attachments/assets/77447da1-3738-49e6-8436-f5fa72553ade" />

## -0.125 MV/m 

<img width="787" height="806" alt="image" src="https://github.com/user-attachments/assets/ebba36e5-ce70-4f67-afa8-facb32cc700a" />

<img width="787" height="806" alt="image" src="https://github.com/user-attachments/assets/7a28ca2a-bac1-4938-8b44-5168144c28c7" />



## Using the beamlossntuple for the beam file 

* In muCool any of the muons that have an energy less than 1 keV will not stop in the lead that is placed at the end of the cell to stop all the muons because any material that isn't helium for these muons has a nearly infinite mean free path
* This means that there are muons that are walking out of the cell and decaying outside the cell when they would be stopped by the lead in reality and suggests that not as many will have their positrons detected. This is shown in the plots below where muons are stopping outside the cell when there is an E-field on that aren't present with no E-field. 
* They are muons with energy less than 1 keV because in the zntuple outside of the cell (150 mm) the muons that are there are the bunch formed by frictional cooling regime, shown in energy versus time plot
* To then get these muons to decay at the end of the cell chosen to use the beamlossntuple and make this a beam file and force those outside of the cell to be at the end 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/e1d0f511-c6f2-4cbe-b902-0baa2471a284" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/7d859151-f00c-43b4-89d1-537d7391883f" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/c621c12f-2dbf-44c3-ad97-0b38dbc5a62f" />


* To do this first take the muons that are beyond where they should have stopped in the lead - 143 mm using the terminal command, awk, shown below 
* These are placed in their own file 
* The all loss file is the beamlossntuple that's only requirement was that it should record muons

```bash

awk '$3 > 143' all_loss.txt > outside_cell.txt

```

* Then set the z position to 143 mm used the python script shown below and wrote them to their own file
* For the x and y positions left them as they were initially 

```python
import numpy as np

filename = 'outside_cell.txt'
x,y,z,Px,Py,Pz,t,PDGid,EventID,TrackID,ParentID,Weight,Bx,By,Bz,Ex,Ey,Ez,ProperTime,PathLength,PolX,PolY,PolZ,InitX,InitY,InitZ,InitT,InitKE = np.loadtxt(filename, unpack=True)

z = 142 

with open('beam.txt', 'a') as f:
		f.write('#x' + ' ' + 'y' + ' ' + 'z' + ' ' + 'Px' + ' ' + 'Py' + ' ' + 'Pz' + ' ' + 't' +  ' ' + 'PDGid' + ' ' + 'EventNum' + ' ' + 'TRACKID' + ' ' + 'Parent' + ' ' + 'Weight' +  ' ' + 'Bx' + ' ' + 'By' + ' ' +  'Bz' + ' ' + 'Ex' + ' ' + 'Ey' + ' ' + 'Ez' + ' ' + 'ProperTime' + ' ' + 'PathLength' + ' ' + 'PolX' + ' ' + 'PolY' + ' ' + 'PolZ'  + ' ' + 'InitX' + ' ' + 'InitY' + ' ' + 'InitZ' + ' ' + 'InitT' + ' ' + 'InitKE' + '\r\n')

f.close()

for i in range(0, len(Px), 1):

	with open('beam.txt', 'a') as f:
		f.write(str(x[i]) + ' ' + str(y[i]) + ' ' + str(z) + ' ' + str(Px[i]) + ' ' + str(Py[i]) + ' ' + str(Pz[i]) + ' ' + str(t[i]) +  ' ' + str(PDGid[i]) + ' ' + str(EventID[i]) + ' ' + str(TrackID[i]) + ' ' + str(ParentID[i])+ ' ' + str(Weight[i]) + ' ' + str(Bx[i]) + ' ' + str(By[i]) + ' ' + str(Bz[i]) + ' ' + str(Ex[i]) + ' ' + str(Ey[i]) + ' ' + str(Ez[i]) + ' ' + str(ProperTime[i]) + ' ' + str(PathLength[i]) + ' ' + str(PolX[i]) + ' ' + str(PolY[i]) + ' ' + str(PolZ[i]) + ' ' + str(InitX[i]) + ' ' + str(InitY[i]) + ' ' + str(InitZ[i]) + ' ' + str(InitT[i]) + ' ' + str(InitKE[i]) + '\r\n')

f.close()

```

* After this use the terminal command, cat, below to combine the files 

```bash 

cat beam.txt beamlossincell.txt beamlossinwalls.txt in_degrader.txt in_lead.txt > new_beam.txt

```
### Introducing an x and y distribution 

* To make sure that the x and y positions were not much larger than would have expected them to be also tried introducing a distribution in x and y 

```python

import numpy as np

filename = 'outside_cell.txt'
x,y,z,Px,Py,Pz,t,PDGid,EventID,TrackID,ParentID,Weight,Bx,By,Bz,Ex,Ey,Ez,ProperTime,PathLength,PolX,PolY,PolZ,InitX,InitY,InitZ,InitT,InitKE = np.loadtxt(filename, unpack=True)

z = 142 

mean = 0
sigma = 5

samples = len(x)

x_dist = np.random.normal(mean, sigma, samples)
y_dist = np.random.normal(mean, sigma, samples)

with open('beam.txt', 'a') as f:
		f.write('#x' + ' ' + 'y' + ' ' + 'z' + ' ' + 'Px' + ' ' + 'Py' + ' ' + 'Pz' + ' ' + 't' +  ' ' + 'PDGid' + ' ' + 'EventNum' + ' ' + 'TRACKID' + ' ' + 'Parent' + ' ' + 'Weight' +  ' ' + 'Bx' + ' ' + 'By' + ' ' +  'Bz' + ' ' + 'Ex' + ' ' + 'Ey' + ' ' + 'Ez' + ' ' + 'ProperTime' + ' ' + 'PathLength' + ' ' + 'PolX' + ' ' + 'PolY' + ' ' + 'PolZ'  + ' ' + 'InitX' + ' ' + 'InitY' + ' ' + 'InitZ' + ' ' + 'InitT' + ' ' + 'InitKE' + '\r\n')

f.close()

for i in range(0, len(Px), 1):

	with open('beam.txt', 'a') as f:
		f.write(str(x_dist[i]) + ' ' + str(y_dist[i]) + ' ' + str(z) + ' ' + str(Px[i]) + ' ' + str(Py[i]) + ' ' + str(Pz[i]) + ' ' + str(t[i]) +  ' ' + str(PDGid[i]) + ' ' + str(EventID[i]) + ' ' + str(TrackID[i]) + ' ' + str(ParentID[i])+ ' ' + str(Weight[i]) + ' ' + str(Bx[i]) + ' ' + str(By[i]) + ' ' + str(Bz[i]) + ' ' + str(Ex[i]) + ' ' + str(Ey[i]) + ' ' + str(Ez[i]) + ' ' + str(ProperTime[i]) + ' ' + str(PathLength[i]) + ' ' + str(PolX[i]) + ' ' + str(PolY[i]) + ' ' + str(PolZ[i]) + ' ' + str(InitX[i]) + ' ' + str(InitY[i]) + ' ' + str(InitZ[i]) + ' ' + str(InitT[i]) + ' ' + str(InitKE[i]) + '\r\n')

f.close()


```

## Reverse E-field 

* For the reverse E-field the same problem happens but at the front of the cell and so the same method can be used but the initial awk command has to be different as shown below 

```bash
awk '$3 < 7.5' all_loss.txt > outside_cell.txt

```

## Running new beam file 

* When running with this file the E-field was turned off to ensure that muons are not reaccelerated 
* Used the high energy physics too to ensure the muons just decayed where they were in the file and to prevent any non-physical treatment of low energy muons

<details>

<summary>input.g4bl</summary>

```
#physics muCool list=0 
physics QGSP_BERT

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

beam ASCII file=new_beam.txt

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

## 0.125 MV/m 

<img width="787" height="806" alt="image" src="https://github.com/user-attachments/assets/fc9a328b-bbee-4a81-bdc3-a40eaeafae57" />

### Over 6000 ns 

<img width="787" height="806" alt="image" src="https://github.com/user-attachments/assets/b2011a50-f628-4fb3-ba70-3486eed4de44" />


## 1e6 events 

* Looks that positive E-field has a higher asymmetry value than no E-field 

<img width="787" height="806" alt="image" src="https://github.com/user-attachments/assets/92470235-7fa9-4afd-bcf5-95e343593e3f" />

<img width="787" height="806" alt="image" src="https://github.com/user-attachments/assets/88112bde-aca4-4505-98b9-e7f8bffb26a5" />

## With negative field and beamloss beam file

<img width="787" height="806" alt="image" src="https://github.com/user-attachments/assets/a6c20946-8b09-4a0f-b143-147f8061ea15" />

<img width="787" height="806" alt="image" src="https://github.com/user-attachments/assets/38d5c674-abd3-4cb5-91be-5d745325481e" />

<img width="787" height="806" alt="image" src="https://github.com/user-attachments/assets/9108aed2-7aca-44b8-8269-10c135824735" />

<img width="787" height="806" alt="image" src="https://github.com/user-attachments/assets/a4b440c0-d14e-4adb-9a46-2276e4b1ab47" />


# Higher statistics

* Even though increasing number of runs it hasn't helped to make the noise in the E-field cases smaller, after double checking it looks that only ~1.2 million muons were run despite the input files having 10e6 and 100e6 in the gaussian beam definition.
* For no E-field case this doesn't happen so not sure if the high electric field is causing problems with the decay.

## 10e6 

<img width="787" height="806" alt="image" src="https://github.com/user-attachments/assets/862e4b30-5dd1-4451-8ab2-76a44b7ee91d" />

<img width="787" height="806" alt="image" src="https://github.com/user-attachments/assets/128f7aa9-855c-466c-a95c-45fa5ac7d144" />

## 100e6 

<img width="787" height="806" alt="image" src="https://github.com/user-attachments/assets/4dd35c3b-c246-4ef4-b4e8-bfaefc46c790" />


## Attempt to fix 

* Tried to define a max time like what is done in the He drift test and event time limit.
* Ran three input files, changing the max time for the list and trackcuts : 2.2e3 ns for both, 2.2e3 ns and 1e9 ns for list and trackcuts and 1e9 ns for both

```
physics muCool list=0 maxTime=2.2e+3

trackcuts keep=mu+,e+ maxTime=2.2e+3

param epsMax=1e-3 evenTimeLimit=60*60*100

```

* The right number of muons were run for each of the input files, but only just over 5 million positrons were emitted when the lead at the end of the cell was accidentally left out. When running with this lead at the end not all the muons were run once again. Not sure if it is the E-field that is causing this to happen or if the muCool physics list is causing it. 

## Exception messages 

* When the lead is included there are the exception messages : Geomfield0003 and GeomNav
* All instances including the no E-field case have event time limit, EM field extending outside world and ProcCuts110
* After looking what the Geomfield0003 error is all could find was that it happens when number of trials is exceeded. When other people have this error it has happened when they have electrons in a strong electric field. Shown below 

https://geant4-forum.web.cern.ch/t/non-physical-chord-lengths-with-comsol-electric-field/12229 

https://geant4-forum.web.cern.ch/t/g4chordfinder-error-exceeded-maximum-number-of-trials/3335

* Event time limit seems related to how long an event can take with the physics steps, after the limit is exceeded the particle is no longer tracked 
* Think the ProCuts is related to the production cuts and these seem to determine whether the EM processes create new secondaries : https://geant4-forum.web.cern.ch/t/interpreting-range-cuts-with-energy-thresholds/5831/2 


## 1e+9 ns 

```
physics muCool list=0 maxTime=1e+9

trackcuts keep=mu+,e+ maxTime=1e+9

trace positrontrace filename=positrontrace require=(PDGid==-11) nTrace=1000 oneNTuple=1 format=asciiExtended 

param epsMax=1e-3 evenTimeLimit=60*60*100
```

### Lead 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/d49201d6-027f-41c6-9e3f-e0c36e0c431f" />

## 2.2e+3 ns 

```

physics muCool list=0 maxTime=2.2e+3
#physics QGSP_BERT

trackcuts keep=mu+,e+ maxTime=2.2e+3

trace positrontrace filename=positrontrace require=(PDGid==-11) nTrace=1000 oneNTuple=1 format=asciiExtended 

param epsMax=1e-3 evenTimeLimit=60*60*100
```

### Lead 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/c6af5d5e-0df5-4ecd-8681-093de56b18da" />

### No lead 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/b2216183-3f3f-4891-8603-329f69571612" />

## Both 

```

physics muCool list=0 maxTime=2.2e+3
#physics QGSP_BERT

trackcuts keep=mu+,e+ maxTime=1e+9

trace positrontrace filename=positrontrace require=(PDGid==-11) nTrace=1000 oneNTuple=1 format=asciiExtended 

param epsMax=1e-3 evenTimeLimit=60*60*100

```

### Lead 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/6caa9698-911f-46d8-89a8-096869d1cd81" />

### No lead 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/aa4ad332-d04d-456a-bf9b-5bc3fcac1085" />


## No E-field 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/b3da0446-492a-40b3-bba3-cffeddd035ed" />

## Nan

From the beam files could see that there were a lot of entries with nan momentum values and sometimes time values, and think that these may have been causing problems with the decay process because it would be getting confused what energy NaN is. To run the simulation so that all muons are run through stopped tracking the positrons because then it would not have to think about decay. Then to calculate asymmetry from the detectors first ran a python script to remove all the entries with NaN entries. 

First introduced a distribution to the x and y values because the muons that left tended to spread out but have also run this without changing x and y to check that this hasn't changed the results drastically. 

Doing these steps allowed the simulation to run for 10e6 muons as well as the decay of their positrons, only losing some because of NaN but this also happened for no E-field.

```python
import numpy as np

filename = 'outside_cell.txt'
x,y,z,Px,Py,Pz,t,PDGid,EventID,TrackID,ParentID,Weight,Bx,By,Bz,Ex,Ey,Ez,ProperTime,PathLength,PolX,PolY,PolZ,InitX,InitY,InitZ,InitT,InitKE = np.loadtxt(filename, unpack=True)

z = 142 

mean = 0
sigma = 5

samples = len(x)

x_dist = np.random.normal(mean, sigma, samples)
y_dist = np.random.normal(mean, sigma, samples)

with open('beam.txt', 'a') as f:
		f.write('#x' + ' ' + 'y' + ' ' + 'z' + ' ' + 'Px' + ' ' + 'Py' + ' ' + 'Pz' + ' ' + 't' +  ' ' + 'PDGid' + ' ' + 'EventNum' + ' ' + 'TRACKID' + ' ' + 'Parent' + ' ' + 'Weight' +  ' ' + 'Bx' + ' ' + 'By' + ' ' +  'Bz' + ' ' + 'Ex' + ' ' + 'Ey' + ' ' + 'Ez' + ' ' + 'ProperTime' + ' ' + 'PathLength' + ' ' + 'PolX' + ' ' + 'PolY' + ' ' + 'PolZ'  + ' ' + 'InitX' + ' ' + 'InitY' + ' ' + 'InitZ' + ' ' + 'InitT' + ' ' + 'InitKE' + '\r\n')

f.close()

with open('nan_outside.txt', 'a') as f:
		f.write('#x' + ' ' + 'y' + ' ' + 'z' + ' ' + 'Px' + ' ' + 'Py' + ' ' + 'Pz' + ' ' + 't' +  ' ' + 'PDGid' + ' ' + 'EventNum' + ' ' + 'TRACKID' + ' ' + 'Parent' + ' ' + 'Weight' +  ' ' + 'Bx' + ' ' + 'By' + ' ' +  'Bz' + ' ' + 'Ex' + ' ' + 'Ey' + ' ' + 'Ez' + ' ' + 'ProperTime' + ' ' + 'PathLength' + ' ' + 'PolX' + ' ' + 'PolY' + ' ' + 'PolZ'  + ' ' + 'InitX' + ' ' + 'InitY' + ' ' + 'InitZ' + ' ' + 'InitT' + ' ' + 'InitKE' + '\r\n')

f.close()


for i in range(0, len(Px), 1):


	if np.isnan(Px[i]) or np.isnan(Py[i]) or np.isnan(Pz[i]) or np.isnan(t[i]) :
		print('got one')
		with open('nan_outside.txt', 'a') as g:
			g.write(str(x_dist[i]) + ' ' + str(y_dist[i]) + ' ' + str(z) + ' ' + str(Px[i]) + ' ' + str(Py[i]) + ' ' + str(Pz[i]) + ' ' + str(t[i]) +  ' ' + str(PDGid[i]) + ' ' + str(EventID[i]) + ' ' + str(TrackID[i]) + ' ' + str(ParentID[i])+ ' ' + str(Weight[i]) + ' ' + str(Bx[i]) + ' ' + str(By[i]) + ' ' + str(Bz[i]) + ' ' + str(Ex[i]) + ' ' + str(Ey[i]) + ' ' + str(Ez[i]) + ' ' + str(ProperTime[i]) + ' ' + str(PathLength[i]) + ' ' + str(PolX[i]) + ' ' + str(PolY[i]) + ' ' + str(PolZ[i]) + ' ' + str(InitX[i]) + ' ' + str(InitY[i]) + ' ' + str(InitZ[i]) + ' ' + str(InitT[i]) + ' ' + str(InitKE[i]) + '\n')
	else:
		with open('beam.txt', 'a') as f:
			f.write(str(x_dist[i]) + ' ' + str(y_dist[i]) + ' ' + str(z) + ' ' + str(Px[i]) + ' ' + str(Py[i]) + ' ' + str(Pz[i]) + ' ' + str(t[i]) +  ' ' + str(PDGid[i]) + ' ' + str(EventID[i]) + ' ' + str(TrackID[i]) + ' ' + str(ParentID[i])+ ' ' + str(Weight[i]) + ' ' + str(Bx[i]) + ' ' + str(By[i]) + ' ' + str(Bz[i]) + ' ' + str(Ex[i]) + ' ' + str(Ey[i]) + ' ' + str(Ez[i]) + ' ' + str(ProperTime[i]) + ' ' + str(PathLength[i]) + ' ' + str(PolX[i]) + ' ' + str(PolY[i]) + ' ' + str(PolZ[i]) + ' ' + str(InitX[i]) + ' ' + str(InitY[i]) + ' ' + str(InitZ[i]) + ' ' + str(InitT[i]) + ' ' + str(InitKE[i]) + '\n')

f.close()
g.close()

filename = 'in_lead.txt'
x,y,z,Px,Py,Pz,t,PDGid,EventID,TrackID,ParentID,Weight,Bx,By,Bz,Ex,Ey,Ez,ProperTime,PathLength,PolX,PolY,PolZ,InitX,InitY,InitZ,InitT,InitKE = np.loadtxt(filename, unpack=True)


for i in range(0, len(Px), 1):


	if np.isnan(Px[i]) or np.isnan(Py[i]) or np.isnan(Pz[i]) or np.isnan(t[i]) or np.isnan(x[i]) or np.isnan(y[i]) or np.isnan(z[i]) :
		print('got one')
		with open('nan_outside.txt', 'a') as g:
			g.write(str(x[i]) + ' ' + str(y[i]) + ' ' + str(z[i]) + ' ' + str(Px[i]) + ' ' + str(Py[i]) + ' ' + str(Pz[i]) + ' ' + str(t[i]) +  ' ' + str(PDGid[i]) + ' ' + str(EventID[i]) + ' ' + str(TrackID[i]) + ' ' + str(ParentID[i])+ ' ' + str(Weight[i]) + ' ' + str(Bx[i]) + ' ' + str(By[i]) + ' ' + str(Bz[i]) + ' ' + str(Ex[i]) + ' ' + str(Ey[i]) + ' ' + str(Ez[i]) + ' ' + str(ProperTime[i]) + ' ' + str(PathLength[i]) + ' ' + str(PolX[i]) + ' ' + str(PolY[i]) + ' ' + str(PolZ[i]) + ' ' + str(InitX[i]) + ' ' + str(InitY[i]) + ' ' + str(InitZ[i]) + ' ' + str(InitT[i]) + ' ' + str(InitKE[i]) + '\n')
	else:
		with open('beam.txt', 'a') as f:
			f.write(str(x[i]) + ' ' + str(y[i]) + ' ' + str(z[i]) + ' ' + str(Px[i]) + ' ' + str(Py[i]) + ' ' + str(Pz[i]) + ' ' + str(t[i]) +  ' ' + str(PDGid[i]) + ' ' + str(EventID[i]) + ' ' + str(TrackID[i]) + ' ' + str(ParentID[i])+ ' ' + str(Weight[i]) + ' ' + str(Bx[i]) + ' ' + str(By[i]) + ' ' + str(Bz[i]) + ' ' + str(Ex[i]) + ' ' + str(Ey[i]) + ' ' + str(Ez[i]) + ' ' + str(ProperTime[i]) + ' ' + str(PathLength[i]) + ' ' + str(PolX[i]) + ' ' + str(PolY[i]) + ' ' + str(PolZ[i]) + ' ' + str(InitX[i]) + ' ' + str(InitY[i]) + ' ' + str(InitZ[i]) + ' ' + str(InitT[i]) + ' ' + str(InitKE[i]) + '\n')

f.close()
g.close()

filename = 'in_degrader.txt'
x,y,z,Px,Py,Pz,t,PDGid,EventID,TrackID,ParentID,Weight,Bx,By,Bz,Ex,Ey,Ez,ProperTime,PathLength,PolX,PolY,PolZ,InitX,InitY,InitZ,InitT,InitKE = np.loadtxt(filename, unpack=True)


for i in range(0, len(Px), 1):


	if np.isnan(Px[i]) or np.isnan(Py[i]) or np.isnan(Pz[i]) or np.isnan(t[i]) or np.isnan(x[i]) or np.isnan(y[i]) or np.isnan(z[i]) :
		print('got one')
		with open('nan_outside.txt', 'a') as g:
			g.write(str(x[i]) + ' ' + str(y[i]) + ' ' + str(z[i]) + ' ' + str(Px[i]) + ' ' + str(Py[i]) + ' ' + str(Pz[i]) + ' ' + str(t[i]) +  ' ' + str(PDGid[i]) + ' ' + str(EventID[i]) + ' ' + str(TrackID[i]) + ' ' + str(ParentID[i])+ ' ' + str(Weight[i]) + ' ' + str(Bx[i]) + ' ' + str(By[i]) + ' ' + str(Bz[i]) + ' ' + str(Ex[i]) + ' ' + str(Ey[i]) + ' ' + str(Ez[i]) + ' ' + str(ProperTime[i]) + ' ' + str(PathLength[i]) + ' ' + str(PolX[i]) + ' ' + str(PolY[i]) + ' ' + str(PolZ[i]) + ' ' + str(InitX[i]) + ' ' + str(InitY[i]) + ' ' + str(InitZ[i]) + ' ' + str(InitT[i]) + ' ' + str(InitKE[i]) + '\n')
	else:
		with open('beam.txt', 'a') as f:
			f.write(str(x[i]) + ' ' + str(y[i]) + ' ' + str(z[i]) + ' ' + str(Px[i]) + ' ' + str(Py[i]) + ' ' + str(Pz[i]) + ' ' + str(t[i]) +  ' ' + str(PDGid[i]) + ' ' + str(EventID[i]) + ' ' + str(TrackID[i]) + ' ' + str(ParentID[i])+ ' ' + str(Weight[i]) + ' ' + str(Bx[i]) + ' ' + str(By[i]) + ' ' + str(Bz[i]) + ' ' + str(Ex[i]) + ' ' + str(Ey[i]) + ' ' + str(Ez[i]) + ' ' + str(ProperTime[i]) + ' ' + str(PathLength[i]) + ' ' + str(PolX[i]) + ' ' + str(PolY[i]) + ' ' + str(PolZ[i]) + ' ' + str(InitX[i]) + ' ' + str(InitY[i]) + ' ' + str(InitZ[i]) + ' ' + str(InitT[i]) + ' ' + str(InitKE[i]) + '\n')

f.close()
g.close()

filename = 'beamlossinwalls.txt'
x,y,z,Px,Py,Pz,t,PDGid,EventID,TrackID,ParentID,Weight,Bx,By,Bz,Ex,Ey,Ez,ProperTime,PathLength,PolX,PolY,PolZ,InitX,InitY,InitZ,InitT,InitKE = np.loadtxt(filename, unpack=True)


for i in range(0, len(Px), 1):


	if np.isnan(Px[i]) or np.isnan(Py[i]) or np.isnan(Pz[i]) or np.isnan(t[i]) or np.isnan(x[i]) or np.isnan(y[i]) or np.isnan(z[i]) :
		print('got one')
		with open('nan_outside.txt', 'a') as g:
			g.write(str(x[i]) + ' ' + str(y[i]) + ' ' + str(z[i]) + ' ' + str(Px[i]) + ' ' + str(Py[i]) + ' ' + str(Pz[i]) + ' ' + str(t[i]) +  ' ' + str(PDGid[i]) + ' ' + str(EventID[i]) + ' ' + str(TrackID[i]) + ' ' + str(ParentID[i])+ ' ' + str(Weight[i]) + ' ' + str(Bx[i]) + ' ' + str(By[i]) + ' ' + str(Bz[i]) + ' ' + str(Ex[i]) + ' ' + str(Ey[i]) + ' ' + str(Ez[i]) + ' ' + str(ProperTime[i]) + ' ' + str(PathLength[i]) + ' ' + str(PolX[i]) + ' ' + str(PolY[i]) + ' ' + str(PolZ[i]) + ' ' + str(InitX[i]) + ' ' + str(InitY[i]) + ' ' + str(InitZ[i]) + ' ' + str(InitT[i]) + ' ' + str(InitKE[i]) + '\n')
	else:
		with open('beam.txt', 'a') as f:
			f.write(str(x[i]) + ' ' + str(y[i]) + ' ' + str(z[i]) + ' ' + str(Px[i]) + ' ' + str(Py[i]) + ' ' + str(Pz[i]) + ' ' + str(t[i]) +  ' ' + str(PDGid[i]) + ' ' + str(EventID[i]) + ' ' + str(TrackID[i]) + ' ' + str(ParentID[i])+ ' ' + str(Weight[i]) + ' ' + str(Bx[i]) + ' ' + str(By[i]) + ' ' + str(Bz[i]) + ' ' + str(Ex[i]) + ' ' + str(Ey[i]) + ' ' + str(Ez[i]) + ' ' + str(ProperTime[i]) + ' ' + str(PathLength[i]) + ' ' + str(PolX[i]) + ' ' + str(PolY[i]) + ' ' + str(PolZ[i]) + ' ' + str(InitX[i]) + ' ' + str(InitY[i]) + ' ' + str(InitZ[i]) + ' ' + str(InitT[i]) + ' ' + str(InitKE[i]) + '\n')

f.close()
g.close()

filename = 'beamlossincell.txt'
x,y,z,Px,Py,Pz,t,PDGid,EventID,TrackID,ParentID,Weight,Bx,By,Bz,Ex,Ey,Ez,ProperTime,PathLength,PolX,PolY,PolZ,InitX,InitY,InitZ,InitT,InitKE = np.loadtxt(filename, unpack=True)


for i in range(0, len(Px), 1):


	if np.isnan(Px[i]) or np.isnan(Py[i]) or np.isnan(Pz[i]) or np.isnan(t[i]) or np.isnan(x[i]) or np.isnan(y[i]) or np.isnan(z[i]) :
		print('got one')
		with open('nan_outside.txt', 'a') as g:
			g.write(str(x[i]) + ' ' + str(y[i]) + ' ' + str(z[i]) + ' ' + str(Px[i]) + ' ' + str(Py[i]) + ' ' + str(Pz[i]) + ' ' + str(t[i]) +  ' ' + str(PDGid[i]) + ' ' + str(EventID[i]) + ' ' + str(TrackID[i]) + ' ' + str(ParentID[i])+ ' ' + str(Weight[i]) + ' ' + str(Bx[i]) + ' ' + str(By[i]) + ' ' + str(Bz[i]) + ' ' + str(Ex[i]) + ' ' + str(Ey[i]) + ' ' + str(Ez[i]) + ' ' + str(ProperTime[i]) + ' ' + str(PathLength[i]) + ' ' + str(PolX[i]) + ' ' + str(PolY[i]) + ' ' + str(PolZ[i]) + ' ' + str(InitX[i]) + ' ' + str(InitY[i]) + ' ' + str(InitZ[i]) + ' ' + str(InitT[i]) + ' ' + str(InitKE[i]) + '\n')
	else:
		with open('beam.txt', 'a') as f:
			f.write(str(x[i]) + ' ' + str(y[i]) + ' ' + str(z[i]) + ' ' + str(Px[i]) + ' ' + str(Py[i]) + ' ' + str(Pz[i]) + ' ' + str(t[i]) +  ' ' + str(PDGid[i]) + ' ' + str(EventID[i]) + ' ' + str(TrackID[i]) + ' ' + str(ParentID[i])+ ' ' + str(Weight[i]) + ' ' + str(Bx[i]) + ' ' + str(By[i]) + ' ' + str(Bz[i]) + ' ' + str(Ex[i]) + ' ' + str(Ey[i]) + ' ' + str(Ez[i]) + ' ' + str(ProperTime[i]) + ' ' + str(PathLength[i]) + ' ' + str(PolX[i]) + ' ' + str(PolY[i]) + ' ' + str(PolZ[i]) + ' ' + str(InitX[i]) + ' ' + str(InitY[i]) + ' ' + str(InitZ[i]) + ' ' + str(InitT[i]) + ' ' + str(InitKE[i]) + '\n')

f.close()
g.close()



```

Then changed the code because realised could just use the beamlossntuple that was all loss, created one for not changing x and y and one for introducing a distribution.

### No distribution in x and y 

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

for i in range(0, len(Px), 1):


	if np.isnan(Px[i]) or np.isnan(Py[i]) or np.isnan(Pz[i]) or np.isnan(t[i]) or np.isnan(x[i]) or np.isnan(y[i]) or np.isnan(z[i]) :
		print('got one')
		with open('nan_outside.txt', 'a') as g:
			g.write(str(x[i]) + ' ' + str(y[i]) + ' ' + str(z[i]) + ' ' + str(Px[i]) + ' ' + str(Py[i]) + ' ' + str(Pz[i]) + ' ' + str(t[i]) +  ' ' + str(PDGid[i]) + ' ' + str(EventID[i]) + ' ' + str(TrackID[i]) + ' ' + str(ParentID[i])+ ' ' + str(Weight[i]) + ' ' + str(Bx[i]) + ' ' + str(By[i]) + ' ' + str(Bz[i]) + ' ' + str(Ex[i]) + ' ' + str(Ey[i]) + ' ' + str(Ez[i]) + ' ' + str(ProperTime[i]) + ' ' + str(PathLength[i]) + ' ' + str(PolX[i]) + ' ' + str(PolY[i]) + ' ' + str(PolZ[i]) + ' ' + str(InitX[i]) + ' ' + str(InitY[i]) + ' ' + str(InitZ[i]) + ' ' + str(InitT[i]) + ' ' + str(InitKE[i]) + '\n')
	else:
		if z[i] > 143 :
			z[i] = 142
			with open('beam.txt', 'a') as f:
				f.write(str(x_dist[i]) + ' ' + str(y_dist[i]) + ' ' + str(z) + ' ' + str(Px[i]) + ' ' + str(Py[i]) + ' ' + str(Pz[i]) + ' ' + str(t[i]) +  ' ' + str(PDGid[i]) + ' ' + str(EventID[i]) + ' ' + str(TrackID[i]) + ' ' + str(ParentID[i])+ ' ' + str(Weight[i]) + ' ' + str(Bx[i]) + ' ' + str(By[i]) + ' ' + str(Bz[i]) + ' ' + str(Ex[i]) + ' ' + str(Ey[i]) + ' ' + str(Ez[i]) + ' ' + str(ProperTime[i]) + ' ' + str(PathLength[i]) + ' ' + str(PolX[i]) + ' ' + str(PolY[i]) + ' ' + str(PolZ[i]) + ' ' + str(InitX[i]) + ' ' + str(InitY[i]) + ' ' + str(InitZ[i]) + ' ' + str(InitT[i]) + ' ' + str(InitKE[i]) + '\n')
		else :
			with open('beam.txt', 'a') as f:
				f.write(str(x[i]) + ' ' + str(y[i]) + ' ' + str(z[i]) + ' ' + str(Px[i]) + ' ' + str(Py[i]) + ' ' + str(Pz[i]) + ' ' + str(t[i]) +  ' ' + str(PDGid[i]) + ' ' + str(EventID[i]) + ' ' + str(TrackID[i]) + ' ' + str(ParentID[i])+ ' ' + str(Weight[i]) + ' ' + str(Bx[i]) + ' ' + str(By[i]) + ' ' + str(Bz[i]) + ' ' + str(Ex[i]) + ' ' + str(Ey[i]) + ' ' + str(Ez[i]) + ' ' + str(ProperTime[i]) + ' ' + str(PathLength[i]) + ' ' + str(PolX[i]) + ' ' + str(PolY[i]) + ' ' + str(PolZ[i]) + ' ' + str(InitX[i]) + ' ' + str(InitY[i]) + ' ' + str(InitZ[i]) + ' ' + str(InitT[i]) + ' ' + str(InitKE[i]) + '\n')

f.close()
g.close()

```

### Distribution in x and y 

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

for i in range(0, len(Px), 1):


	if np.isnan(Px[i]) or np.isnan(Py[i]) or np.isnan(Pz[i]) or np.isnan(t[i]) or np.isnan(x[i]) or np.isnan(y[i]) or np.isnan(z[i]) :
		print('got one')
		with open('nan_outside.txt', 'a') as g:
			g.write(str(x[i]) + ' ' + str(y[i]) + ' ' + str(z[i]) + ' ' + str(Px[i]) + ' ' + str(Py[i]) + ' ' + str(Pz[i]) + ' ' + str(t[i]) +  ' ' + str(PDGid[i]) + ' ' + str(EventID[i]) + ' ' + str(TrackID[i]) + ' ' + str(ParentID[i])+ ' ' + str(Weight[i]) + ' ' + str(Bx[i]) + ' ' + str(By[i]) + ' ' + str(Bz[i]) + ' ' + str(Ex[i]) + ' ' + str(Ey[i]) + ' ' + str(Ez[i]) + ' ' + str(ProperTime[i]) + ' ' + str(PathLength[i]) + ' ' + str(PolX[i]) + ' ' + str(PolY[i]) + ' ' + str(PolZ[i]) + ' ' + str(InitX[i]) + ' ' + str(InitY[i]) + ' ' + str(InitZ[i]) + ' ' + str(InitT[i]) + ' ' + str(InitKE[i]) + '\n')
	else:
		if z[i] > 143 :
			z[i] = 142
			with open('beam.txt', 'a') as f:
				f.write(str(x_dist[i]) + ' ' + str(y_dist[i]) + ' ' + str(z) + ' ' + str(Px[i]) + ' ' + str(Py[i]) + ' ' + str(Pz[i]) + ' ' + str(t[i]) +  ' ' + str(PDGid[i]) + ' ' + str(EventID[i]) + ' ' + str(TrackID[i]) + ' ' + str(ParentID[i])+ ' ' + str(Weight[i]) + ' ' + str(Bx[i]) + ' ' + str(By[i]) + ' ' + str(Bz[i]) + ' ' + str(Ex[i]) + ' ' + str(Ey[i]) + ' ' + str(Ez[i]) + ' ' + str(ProperTime[i]) + ' ' + str(PathLength[i]) + ' ' + str(PolX[i]) + ' ' + str(PolY[i]) + ' ' + str(PolZ[i]) + ' ' + str(InitX[i]) + ' ' + str(InitY[i]) + ' ' + str(InitZ[i]) + ' ' + str(InitT[i]) + ' ' + str(InitKE[i]) + '\n')
		else :
			with open('beam.txt', 'a') as f:
				f.write(str(x[i]) + ' ' + str(y[i]) + ' ' + str(z[i]) + ' ' + str(Px[i]) + ' ' + str(Py[i]) + ' ' + str(Pz[i]) + ' ' + str(t[i]) +  ' ' + str(PDGid[i]) + ' ' + str(EventID[i]) + ' ' + str(TrackID[i]) + ' ' + str(ParentID[i])+ ' ' + str(Weight[i]) + ' ' + str(Bx[i]) + ' ' + str(By[i]) + ' ' + str(Bz[i]) + ' ' + str(Ex[i]) + ' ' + str(Ey[i]) + ' ' + str(Ez[i]) + ' ' + str(ProperTime[i]) + ' ' + str(PathLength[i]) + ' ' + str(PolX[i]) + ' ' + str(PolY[i]) + ' ' + str(PolZ[i]) + ' ' + str(InitX[i]) + ' ' + str(InitY[i]) + ' ' + str(InitZ[i]) + ' ' + str(InitT[i]) + ' ' + str(InitKE[i]) + '\n')

f.close()
g.close()
```




