## With an 800 micron degrader 

* Want to see if changing the density of the helium when defining as a material in musrSim matches the output from g4beamline 
* This is to check that the helium is defined as a gas in musrSim 

## Range graphs 

* Using the SRIM and TRIM calculation for range tables changed the density of the helium to the three densities sampled below : 1, 5 bar and 5 mbar 
* Plotted the range for 10 keV to 4 MeV  

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/b0d234e6-17b7-431c-928d-1793b9b9741f" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/ef05850d-2b7b-42a1-ad61-d14e4c976956" />

* Below shows the range graph for the range of energies that entered the gas cells shown below 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/7c842bf5-8c75-4760-b644-5ac5ebef1f5f" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/b900cadd-3202-49f5-b66b-62541b7f5b97" />

## Range curve below 30 cm for 1 bar 290 K helium

* This suggests in 30 cm of 1 bar helium will need muons to be energy less than 0.5 MeV

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/87c4d254-26fe-479e-8fab-ee84eb3171cd" />

## Runs done 

* 60108 : 1 bar helium, 300 mm long, 20 mm radius, 800 microns mylar 
* 60109 : 5 bar helium, 300 mm long, 20 mm radius, 800 microns mylar 
* 60110 : 5 mbar helium, 300 mm long, 20 mm radius, 800 microns mylar 
* 60111 : vacuum, 300 mm long, 20 mm radius, 800 microns mylar 
* 60113 : 1 bar helium, 300 mm long, 20 mm radius, 850 microns mylar 
* 60114 : 1 bar helium, 300 mm long, 20 mm radius, 850 microns mylar, 100 microns Al
* 60115 : 1 bar helium, 300 mm long, 20 mm radius, 800 microns mylar, 100 microns Al
* 60116 : 1 bar helium, 300 mm long, 20 mm radius, 100 microns Al 
* 60117 : 1 bar helium, 300 mm long, 20 mm radius, 570 microns mylar, 100 microns Al 
* 60118 : 1 bar helium, 300 mm long, 20 mm radius, 600 microns mylar, 100 microns Al 
* 60119 : 1 bar helium, 300 mm long, 20 mm radius, 650 microns mylar, 100 microns Al 
* 60120 : 1 bar helium, 300 mm long, 20 mm radius, 700 microns mylar, 100 microns Al 
* 60121 : 1 bar helium, 300 mm long, 20 mm radius, 750 microns mylar, 100 microns Al 
## Choosing thicknesses to run 

* To chose which thicknesses to run decided to try and match the thicknesses to areal densities that have produced stopped muons/lowered their energy enough 
* First tried to match the areal density of the SiC target that was in the mac file which when run had a height of over 2000 for the muons decayed in the gas cell
* SiC had a mass density of 3.21 $g/cm^{3}$ and so corresponded to a mylar thickness of 570 microns and 100 microns of Aluminium 
* Then from the 850 microns mylar degrader with no electrode showed a height of over 5000, but with electrode added it was lower and so used the areal density to calculate how much thinner to make the mylar to get the same result. This gave an answer between 600 and 650 microns 

### Best candidates (for 1 bar helium and electrode)

The runs shown below show the most muons stopping in the gas cell, need to add the walls of the gas cell, and check with g4beamline low energy physics if the number stopping in the gas seems right.  

* 60119 : 1 bar helium, 300 mm long, 20 mm radius, 650 microns mylar, 100 microns Al 
* 60120 : 1 bar helium, 300 mm long, 20 mm radius, 700 microns mylar, 100 microns Al 

### 60119 

* 1 bar helium over 300 mm 
* 650 micron mylar degrader 
* 100 micron Al electrode 
* Have more stopping in the gas cell 

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/58f05b28-7a14-4be5-be49-172af4906da5" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/db7ec97c-93c6-48b9-b33d-a16759611d1a" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/1155d135-54e0-43d0-899c-be87981e8c8e" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/1223887f-2897-41f2-b756-7aad797acddb" />


### 60120 

* 700 microns mylar degrader 
* 100 microns Al electrode
* 1 bar helium 300 mm 

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/c6e6337b-ad7c-4a4a-93b5-107a42586548" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/ff60c561-8a0f-4f90-a724-9aa09902924d" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/43ebb3b3-5974-4535-a883-78413775b4e2" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/dffdf6df-e16a-42db-84db-55e68ce55f16" />


## Checking the output 

* Below shows the energy distribution for a beam with a mean energy 4 MeV and 2 % energy spread after going through an 800 micron degrader 
* This is the energy distribution that is going through the helium at different densities shown 
* This was run using high energy physics list because musrSim was not run with low energy physics implemented and the low energy physics only works for interactions of positive muons with helium 

<details>

<summary>input.g4bl</summary>


```

physics QGSP_BERT

trackcuts keep=mu+ maxTime=1e+9 steppingVerbose=1

param epsMax=1e-3

**********************************Parameters******************************************

************************************Gas cell*******************************************
* cell dimensions in mm defined, and He-4 gas parameters defined

# how far from the start of the world the gas cell will begin
param cell_start=10.0

# length and radius dimensions
param -unset cell_length=300.0
param -unset cell_radius=40.0

# Gas constant cm3*atm/K/mol
param R=82.056

# mass and temperature of He-4
param MHe=4.002602
param He_temp=290

# mbar, converted to atm 
param -unset Pressure=1000/1013 
param He_density=($Pressure*$MHe)/($R*$He_temp)

*****************************Fields*************************************************

# magnetic fields
param sol_inner_R=$cell_radius+0.1 
param sol_outer_R=$sol_inner_R+2

****************************Placing the gas cell*************************************

# define He-4 gas at some density and temperature
material He Z=2 A=$MHe state=g density=$He_density temperature=$He_temp pressure=$Pressure

# creating the gas cell and placing the cell
tubs gas_cell outerRadius=$cell_radius length=$cell_length material=Vacuum color=0,1,0
place gas_cell z=$cell_start+($cell_length*0.5)


*******************************Degrader parameters**************************************
* degrader thickness in mm

# in mm
param -unset degrader_thickness=0.8

# in K
param degrader_temp=298

# defining the degrader and placing the degrader
tubs degrader outerRadius=$cell_radius length=$degrader_thickness material=MYLAR color=1,0,0 
place degrader z=0.9*$cell_start


*****************************Fields****************************************************

************************Electric field*************************************************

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

zntuple zloop=-$cell_start:($cell_start+$cell_length):10 format=asciiExtended

***********************beamlossntuple trace profile***********************************

beamlossntuple $He_density filename=beamloss require=(z>$cell_start&&z<$cell_start+$cell_length&&(Pz*Pz+Py*Py+Px*Px)<0.0001&&PDGid==-13&&(x*x+y*y<$cell_radius*$cell_radius)) format=asciiExtended

profile filename=profile.txt particle=mu+ zloop=-$cell_start:($cell_start+$cell_length):10 coordinates=centerline

*****************************timentuples***********************************************

do tim 0 1000
  timentuple time_output file=time_output time=$tim format=asciiExtended referenceParticle=1
enddo 

```


</details>

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/279c1f5f-b105-4782-b715-d31d06ab5258" />

* But with the 50 micron beam window it actually goes through 850 microns of mylar before reaching the helium 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/cadfe99c-1280-4824-b421-b3cced6e3250" />

## Runs

### 60108

* 1 bar of helium 
* 300 mm long and 20 mm radius 
* 800 micron mylar degrader 
* From the range calculations everything below 0.6 MeV should decay in the gas cell 
* Backward detector has more muons decaying in the gas cell than the forward detector 

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/8c5dfe18-cd64-4516-ac58-068f61d07ed0" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/6916c597-d24f-4f69-ae2d-767ab6c6b711" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/34e3bd5d-56b6-4c43-bea5-6d48a1eb9b17" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/25a057eb-90c5-43a3-b5b9-f60d840210d4" />


* Visualisation of the musrSim shown below 

<img width="598" height="597" alt="image" src="https://github.com/user-attachments/assets/c4aebe3f-8f77-4ff6-a0fb-40db0660e8fc" />


### 60109 

* Wanted to see if could change the density of the helium, the default G4_He is a bar 
* Defined helium at different density, $8.30 \ \times 10^{-4} \ g/cm^{3}$ (5 bar at 290 K)
* With 800 micron mylar degrader
* A lot more stop in the gas cell which is as expected because it is five times as dense as 60108 run 

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/2796d4ba-59f2-4de9-90d1-6b4496f25857" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/0312d25a-27b0-4cd5-a34d-2c36ee4af5e7" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/266f20c2-7b35-4438-8fe1-dafe1e65993d" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/08842699-905d-477d-9475-a727a2d84954" />


### 60110 

* 800 micron degrader 
* 5 mbar helium at 290 K, $8.30 \ \times 10^{-7} \ g/cm^{3}$
* Looks like the 5 mbar helium isn't doing much, as expected by the range curve with 10 keV having a range of over a metre 

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/f3f1c070-8fc1-4ad5-b0a1-e2b30ed7b597" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/75a84996-6ca6-4ff0-a549-c644a6c1ad39" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/053e4184-41b9-4733-a735-98155af1fc0f" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/65a7730c-a8bb-4d94-b053-ee0653186a6d" />


### 60111 Changing the helium to vacuum 

* Changed the helium to vacuum to check how the degrader was impacting the output 
* Wanted to see if any were stopping in the 5 mbar 
* Looks to be slightly fewer muons stopping in the gas cell, suggests the 5 mbar was responsible for a few hundred muons stopping in the helium 

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/262d478c-2a45-4341-ba72-b60487430197" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/8544707a-8493-44ac-99a3-acedcb8a1f53" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/badb1396-f8b2-4fd1-bde0-b3379e4b7798" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/caa8fe52-c163-416a-9524-7222c013dde8" />


### 60113 

* 850 micron degrader 
* 1 bar of 290 K helium for 300 mm
* Have more stopping in the gas cell than with 800 microns of mylar and 1 bar of helium 

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/12976fba-6af4-43fb-b8cf-16107fa4edd6" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/9823f03d-c728-4268-aca1-07308c637745" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/2e38df7d-d0ac-4e40-a30f-9e5bd69b6e8b" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/499a8fbc-15c0-48c6-814f-f7f21c275ba6" />



### 60114 

* 850 micron mylar degrader 
* 100 micron aluminium 
* 1 bar 290 K helium for 300 mm 

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/bc97303e-7409-473b-a8d9-c4e8131aaf96" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/548156f0-08d7-4075-9763-3feaa7a1507e" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/47fc4bba-05ba-4e8e-911a-51b9064dd438" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/c3f144da-f791-4c37-b824-4c3846c1a951" />


### Distributions from degraders 

* TRIM calculation of 900 microns of mylar and 100 microns of aluminium 
* G4beamline calculation using high energy physics list 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/f38df8fb-a696-4437-925e-e6502ee9afcd" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/5801c595-760e-4d9c-a50b-7ef5f1b8cb87" />


### 60115 

* 800 micron mylar degrader
* 100 micron aluminium 
* 1 bar 290 K helium 


<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/d8effd35-388a-47d6-ac5e-5c6c40629348" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/611615c9-ff52-4c56-8b8a-f55c418a7f23" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/5ee2727b-e32d-4a22-bc69-72ad78fd8e95" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/4ac4da9c-614d-4eea-851d-f06533fcfe6f" />


* TRIM calculation of 850 microns of mylar and 100 microns of aluminium and the G4beamline calculation for the same degraders 
* It's an extra 50 microns for the degrader because in the musrSim there is a 50 micron mylar window before the gas cell 
* The g4beamline distribution spans up to 2 MeV whereas TRIM has all the energies below ~ 1.5 MeV

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/8e205f95-ff6d-4108-8e9b-d061f57586da" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/084d36aa-7e08-4f06-a991-5e2010017ed1" />


### 60116 

* No mylar degrader
* Aim to see how the helium and aluminium behave 
* 1 bar 290 K helium 
* Removing the mylar did not increase the number of muons that decayed in the gas cell, instead more have decayed past the gas cell, showing the importance of the mylar degrader 

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/3070b53e-a092-4c9f-b1b4-ef918ed69911" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/de0b592f-c383-485b-b200-e064e5669a59" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/fb1a2bc2-7d15-44e2-b7d4-05aff4082a42" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/3b77c0ab-9fef-41f2-a0a2-bcd8a7c37d3c" />

### 60118 

* 1 bar helium 
* 600 micron mylar degrader 
* 100 microns Al 

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/30c01ea5-411f-4e5e-97f0-c668115b782b" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/358cf14a-6cf4-4b7e-a933-7cd161910410" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/e7c13c9b-a9c8-4f5d-b1be-3e1457d117ac" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/8c9859d0-4b45-400b-892a-4771a85c0183" />

### 60119 

* 1 bar helium over 300 mm 
* 650 micron mylar degrader 
* 100 micron Al electrode 
* Have more stopping in the gas cell 

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/58f05b28-7a14-4be5-be49-172af4906da5" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/db7ec97c-93c6-48b9-b33d-a16759611d1a" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/1155d135-54e0-43d0-899c-be87981e8c8e" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/1223887f-2897-41f2-b756-7aad797acddb" />


### 60120 

* 700 microns mylar degrader 
* 100 microns Al electrode
* 1 bar helium 300 mm 

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/c6e6337b-ad7c-4a4a-93b5-107a42586548" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/ff60c561-8a0f-4f90-a724-9aa09902924d" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/43ebb3b3-5974-4535-a883-78413775b4e2" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/dffdf6df-e16a-42db-84db-55e68ce55f16" />


### 60121 

* 750 microns mylar degrader 
* 100 microns Al electrode 

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/7fe9284a-edae-4a15-adf7-550fcb59e3ff" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/a5af80f2-9201-4117-9500-8432f7108dcd" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/b58435de-b153-4efb-bd4a-f9176c8202d2" />
<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/959f0db4-0d64-4aac-8bc5-9211927b5b70" />
