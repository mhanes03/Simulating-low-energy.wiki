## Transverse compression 

In the muCool device transverse compression happens in the first stage after the muons have been nearly stopped in the helium gas, in our scheme not sure when to have the transverse compression. To see where best to place this will first try transversely compressing a low energy beam that is produced from current schemes. Will also see the impact on different energy muon beams using gaussian beams within G4Beamline. 

<details>
<summary>x_versus_y_energy.gpl</summary>

```
# Load styles
load "~/nature.journal"
load "~/gpls/bluegold-sl.colour"

cd 'zntuples' 

start = 0
end = 1000
step = 10

set term pdfcairo

set xlabel "x (mm)"
set ylabel "y (mm)" 

set logscale cb
set format cb "10^{%T}"
set cbrange [1e-1:5e6]

set cblabel 'Energy (eV)'

set palette rgb 33,13,10
set colorbox

files(n) = sprintf('Z%d.txt', n)

do for [i=start:end:step] {set output sprintf('%d_with_energy.pdf', i) 
p[][] files(i) u 1:2:(((((($4)**2)+(($5)**2)+(($6)**2))/(2*105.66))*1e6)) w p palette title sprintf('z = %d mm', i)}

```

</details>

<details>

<summary>Px_v_Py_Pz.gpl</summary>

```
# Load styles
load "~/nature.journal"
load "~/gpls/bluegold-sl.colour"

cd 'zntuples' 

start = 0
end = 1000
step = 10

set term pdfcairo

set xlabel "Px (MeV/c)"
set ylabel "Py (MeV/c)" 

set cblabel 'Pz (MeV/c)'

set logscale cb
set format cb "10^{%T}"
set cbrange [1e-10:1e2]

set logscale x
set format x "10^{%T}"

set logscale y
set format y "10^{%T}"

set palette rgb 33,13,10
set colorbox

files(n) = sprintf('Z%d.txt', n)

do for [i=start:end:step] {set output sprintf('%d_with_pz.pdf', i) 
p[][] files(i) u abs(4):abs(5):abs(6) w p palette title sprintf('z = %d mm', i)}

```

</details>



## Mylar beam file 

This is using a higher energy beam file, this is the result after a 4 MeV surface muon beam with a 2 % momentum spread went through 1 mm of mylar, wanted to see how having a transverse field worked. The hope is that we can lose some energy from the transverse field to increase efficiency.

## Er = 0 MV/m Ez = 0 MV/m

### zntuples

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/94731cb0-a2a2-4f48-a6f3-03ff8be9792a" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/9c31fa52-e6cc-43b3-9149-969b348c832c" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/cee544e4-2f5a-478c-b11c-b43c591bcb46" />

### tntuples

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/98a625fe-457f-46c5-80bd-f54948e6a220" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/3d723365-8976-4174-9a95-07c3aae3733b" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/471e2e39-e57e-4c11-8207-c58643a9e2a2" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/e941487a-ee8d-4bda-9fd0-b5e3d7ee513f" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/fc52bb6a-4937-4560-997c-200158c42df6" />


### Efficiency 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/4ff7612a-0de0-464b-8690-c693fc89c007" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/aa2ea5e9-9359-4ec4-982b-678f6a2fc85c" />


## Er = -0.1 MV/m Ez = 0 MV/m

### zntuples

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/773cc96a-dbf1-43f3-b5c3-d563b8f1f517" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/5ecfaec8-564e-4442-8423-66042073d8fd" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/e746d2cc-c06c-488a-8fc3-3a02f93412b8" />

### tntuples

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/143e959e-e420-4931-a6b1-f9ecced52b53" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/ca9c7c4e-3d81-4ba5-907b-517717c784d4" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/31af62cc-4f5a-49ab-890f-11b8a46747d3" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/079661bb-d023-4f56-97bc-2c5c1a328aa6" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/cb9ba907-9222-440b-a854-3b13de2b1d08" />


### Efficiency 
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/ee86009d-4a81-4bc1-9e16-312d3741e973" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/70cb767a-72fc-4601-9725-cb31e6a98f4c" />

### Px versus Py from timentuples

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/7d5e7543-0cee-4a64-b7cd-a56890ee0b5f" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/1d010d5a-03c9-4b71-a20c-5c0e74cdda6b" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/39318ac7-7523-4c6e-ae28-6190df42f008" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/ca04c3cc-2c17-45c3-a67d-4e23a48d2bb1" />



## Er = 0.1 MV/m Ez = 0 MV/m

### zntuples

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/06aad9d3-9060-4326-b056-b77fef5ab2e0" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/56930e3f-f9cc-475d-9ff1-a78fe113e3e2" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/cc942cc8-7fec-40d0-8e59-4f8cc6268e82" />

### tntuples

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/35a57be7-7b83-4b39-bab5-206b63aec770" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/13cb2b9b-df71-4712-af0d-c87675c944aa" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/ae865c1b-893c-4b17-8584-aa835f6ee1a6" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/d1732ab1-4473-405c-ad3a-ae9a290b3eb6" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/56ad3d8e-5f2c-499b-a6db-d30069eac76b" />


### Efficiency

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/7d038263-14d6-441e-8632-1e4150b23bee" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/f76565c4-eb4c-4303-9473-cc7b7a2bf1d8" />

## Er = -0.1 MV/m Ez = 0.04 MV/m (0.02 MV)

### tntuples



### Efficiency 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/f5d6e1f9-0788-4902-b7f6-cb9305758cff" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/38f40de1-844e-4333-80dc-de7a6d266a56" />


## Er = -0.1 MV/m Ez = 0.08 MV/m (0.04 MV)

### tntuples 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/619549ee-da96-4532-b68d-61cf2aa60709" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/82c14ea7-d28b-4728-8a72-9caf55c79b3f" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/95e94c95-ed0a-4340-82e1-c6aaf49a9e4f" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/0fd02185-aeb4-4c60-a2af-5fb2ab194688" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/96eb543a-d8a9-4eba-9ef5-6159bcab5d8d" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/97bb62ed-f9aa-44c3-830b-515e3d37c86a" />

### Efficiency 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/f0ae0028-4d42-4c0f-b775-f6f8c3c6965a" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/96657c6e-d992-43b7-9da8-d57ec3ec5fc6" />


## Er = 0 MV/m Ez = 0.08 MV/m (0.04 MV)

### tntuples

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/4c68f30a-6da8-4b7b-96ed-25e7fda0c194" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/220d7a77-0f6c-4b5d-8fae-e71b1b6cb18a" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/cd61d5e0-43ca-493c-ab91-49168be99e57" />

### Efficiency

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/b2df2bcb-2084-4364-8653-c5e509b4b8f2" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/c7ae4e57-21b3-477e-8af5-0d00d6065519" />


## Gaussian beams 

## 10 keV beam 

Instead of doing it on a pencil decided to try a 5 % energy spread for a 10 keV beam, the aim was to see what would happen to muons that are able to frictionally cooled, because not sure whether should be doing transverse before, after or during the longitudinal frictional cooling. Also wanted to verify the direction of the E-field needed in the r direction, because using a cylinder so using r,z coordinates. The value of 0.1 MV/m was chosen as the starting point because this is what is used in the muCool device. 

First plotted the x and y scatter plots for both electric field directions and you can see that the negative field reduces the size of the beam spot. They reach the same energy range this may be because they are being frictionally cooled but can check this by applying the same electric field to muons above 50 keV. The electric field in the r direction would also mean that Pz value would decrease and so it may not be able to propagate in the z direction anymore because the muons stop after 10 mm in the helium gas cell. To check this plotted the Px versus Py and colour the points by the Pz value, from these plots it looks as though the Pz decreases and it is gained by the Px and Py as expected, this will be why they don't propagate in z anymore.  

<details>
<summary>input.g4bl</summary>

```
physics muCool list=0 disable=decay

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

**********************************Parameters******************************************

************************************Gas cell*******************************************
* cell dimensions in mm defined, and He-4 gas parameters defined

# how far from the start of the world the gas cell will begin
param cell_start=10.0

# length and radius dimensions
param -unset cell_length=500.0
param -unset cell_radius=30.0

****************************Placing the gas cell*************************************

tubs gas_cell outerRadius=$cell_radius length=$cell_length material=He color=0,1,0

place gas_cell z=$cell_length/2

*****************************Fields****************************************************

************************Electric field*************************************************

# electric field / MV/m
param -unset E_field_magnitude=0.1

************************Electric field*************************************************

fieldexpr E_forward length=$cell_length radius=$cell_radius Er=-$E_field_magnitude

place E_forward z=$cell_length/2

*****************************Magnetic field********************************************

fieldmap HIFImap filename=HIFI_2D_symm.BLFieldMap

# field lines shown in visualisation
fieldlines exit=1 center=0,0,$cell_start nLines=100

place HIFImap z=$cell_length/2 current=5

********************************Setting up the beam************************************

# mean momentum value chosen for Gaussian beam
param Ek=1e-2 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=0 sigmaX=5 sigmaY=5 meanMomentum=$P sigmaP=0.05*$P nEvents=10e3 particle=mu+ polarization=0,0,1

************************Setting up the tuples*****************************************

fieldntuple field file=field z=-10,1010,1 format=ascii

**************************zntuple*****************************************************

zntuple zloop=0:1010:10 format=asciiExtended require=(PDGid==-13)

profile filename=profile.txt particle=mu+ zloop=-$cell_start:($cell_start*2+$cell_length):10 coordinates=centerline

```

</details>


## Er = 0.1 MV/m (0.05 MV)

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/c19fd77d-d591-41df-b454-e4a1f139eead" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/8368c81b-ba81-4df4-bf71-f54478651252" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/1c652144-99d1-4439-8be9-6775a67dd428" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/0f0874b5-6e62-470f-b7ec-94de9a99a0f7" />


## Er = -0.1 MV/m (-0.05 MV)

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/01354d7f-d890-45ab-95d8-ef5216dc158f" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/e46960a5-b8f8-46ab-a77a-4c3f104fe376" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/0bb5dd4f-a33f-4605-8a32-79b463fe20ef" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/2481f8f3-788f-4e18-bd4a-e75791be04bb" />

## Adding an Ez with Er

So that the muons don't stop after 10 mm simulated a longitudinal electric field with the radial field. Can see that the muons can now propagate through the cell because the muons can now gain energy in the z direction. The muons do not make it past 260 mm which looking at the gif below seems to be because muons don't seem to be able to survive after 2000 ns but not sure why because decay is off. 

<details>
<summary>input.g4bl</summary>

```
physics muCool list=0 disable=decay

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

**********************************Parameters******************************************

************************************Gas cell*******************************************
* cell dimensions in mm defined, and He-4 gas parameters defined

# how far from the start of the world the gas cell will begin
param cell_start=10.0

# length and radius dimensions
param -unset cell_length=500.0
param -unset cell_radius=30.0

****************************Placing the gas cell*************************************

tubs gas_cell outerRadius=$cell_radius length=$cell_length material=He color=0,1,0

place gas_cell z=$cell_length/2

*****************************Fields****************************************************

************************Electric field*************************************************

# electric field / MV/m
param -unset E_field_magnitude=0.1

************************Electric field*************************************************

fieldexpr E_forward length=$cell_length radius=$cell_radius Er=-$E_field_magnitude Ez=0.1

place E_forward z=$cell_length/2

*****************************Magnetic field********************************************

fieldmap HIFImap filename=HIFI_2D_symm.BLFieldMap

# field lines shown in visualisation
fieldlines exit=1 center=0,0,$cell_start nLines=100

place HIFImap z=$cell_length/2 current=5

********************************Setting up the beam************************************

# mean momentum value chosen for Gaussian beam
param Ek=1e-2 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=0 sigmaX=5 sigmaY=5 meanMomentum=$P sigmaP=0.05*$P nEvents=10e3 particle=mu+ polarization=0,0,1

************************Setting up the tuples*****************************************

fieldntuple field file=field z=-10,1010,1 format=ascii

**************************zntuple*****************************************************

zntuple zloop=0:1010:10 format=asciiExtended require=(PDGid==-13)

profile filename=profile.txt particle=mu+ zloop=-$cell_start:($cell_start*2+$cell_length):10 coordinates=centerline
```

</details>
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/e450b841-2575-4faf-b925-be90877eed8a" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/56073d33-45b9-4fb1-93aa-eeaf6ec1b629" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/9821c61e-574b-4f62-bc07-7119e1a92b89" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/3ef71c15-f316-4fae-9e33-65d60d263fdb" />

<img width="373" height="263" alt="energy_v_time_log" src="https://github.com/user-attachments/assets/2ce70ba2-052e-482d-890c-468388e2c412" />

From the plots below the momentum values converge towards 0.1 MeV/c, this suggests this is the equilibrium value for the density of helium and electric field values. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/8d756311-bc11-4f75-a79e-c65986e7d80f" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/05330b58-2586-48c1-8da7-494310f66134" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/41600e2a-7678-4b6b-a47b-939905fd55b0" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/38c0d4c5-dcd0-4da8-bd9b-f17ccd380d0b" />

## Energy distributions along the cell 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/260c1292-6ac5-4479-bfe3-21f37193aab8" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/872f9b26-65ca-41d0-99be-a722df759d92" />

## Time distributions

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/12f0cc48-5d3b-4fcc-be85-0f21c1cd16dc" />

## Number of muons versus z 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/73e52758-868a-47fb-aac5-e410aed67b43" />

## Sampling Er values 

Sampling 0.2, 0.05, 0.025 and 0.125 MV/m for the same cell because want to see how much smaller the beam spot will get 

## Fitting a 2D gaussian to the beam spots 


