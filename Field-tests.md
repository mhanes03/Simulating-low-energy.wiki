# Field tests 

From the stopping distributions for the higher stopping powers it became clear that the electric field may not be starting where it was intended to, to check this ran the input file with a fieldntuple. To save time changed the physics list back to QGSP_BERT and used the small electric field $0.1 \ MV/m$, the input file is shown below. Ran this input file using the same bash script used in adding electric fields page to alter the position of the electric field. 

<details>
<summary>low_energy.g4bl</summary>

```
* produces a He-4 gas cell, with a degrader of chosen width and material 
* using a BLtrack file for the beam and has a simple solenoidal field
*
* creates a zntuple, timentuple, profile ntuple, and a beamlossntuple 

#physics muCool list=0 disable=Decay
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
param -unset cell_length=1000.0
param -unset cell_radius=40.0

# Gas constant cm3*atm/K/mol
param R=82.056

# mass and temperature of He-4
param MHe=4.002602
param He_temp=10

# 60 mbar, converted to atm 
param -unset Pressure=60/1013 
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

# electric field / MV/m
param -unset E_field_magnitude=0.1

param -unset factor=0.5
param -unset position=$cell_start+($cell_length*$factor)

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

************************Electric field*************************************************
# want to have an artifical spike in the electric field at position along the cell

fieldexpr E_forward length=$cell_length-($position-$cell_start) radius=$cell_radius Ez=$E_field_magnitude 

place E_forward z=$position

********************************Setting up the beam************************************

# more realistic beam
beam ASCII file=$beam_filename beamZ=-$cell_start nEvents=5000

particlecolor mu+=1,0,0

************************Setting up the tuples*****************************************

fieldntuple field file=field z=10,1010,10 format=ascii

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

## Run one 
The figure below was plotted using the script below, from the plots it is clear the electric field is not being placed where it is intended, when run for the same length of 500 mm, as done in adding electric, it is evident that the electric field is placed wrong and explains the shapes of the stopping distributions.

```
# electric field / MV/m
param -unset E_field_magnitude=0.1

param -unset factor=0.5
param -unset position=$cell_start+($cell_length*$factor)

************************Electric field*************************************************
# want to have an artifical spike in the electric field at position along the cell

fieldexpr E_forward length=$cell_length-($position-$cell_start) radius=$cell_radius Ez=$E_field_magnitude 

place E_forward z=$position
```

<details>
<summary>plot_fields.gpl</summary>

```
# Load styles
load "~/gpls/nature.journal"
load "~/gpls/bluegold-sl.colour"

#set format y '%1.0f'
set format x '%1.0f'

################################ Muons stopped by z ############################

set term pdfcairo

# Set axis labels
set xlabel "z (mm)"
set ylabel "Ez"

set style fill solid 0.5

set output 'electric_field.pdf'

set multiplot layout 2,2 columns

# plots the z stopping distance distribution
p[0:1010][0:0.15] '0.25/field.txt' u 3:10 w l title '0.25'

p[0:1010][0:0.15] '0.50/field.txt' u 3:10 w l title '0.50'

p[0:1010][0:0.15] '0.00/field.txt' u 3:10 w l title 'full cell'

p[0:1010][0:0.15] '0.75/field.txt' u 3:10 w l title '0.75'

unset multiplot 
```


</details>
<img width="687" height="421" alt="ez_z_original_positions" src="https://github.com/user-attachments/assets/8c73240a-9109-4a1a-b612-b639283d06ed" />

For the earlier simulations the electric field for the cell of 500 mm was as shown below, and when comparing where the electric field is placed it is clear that it can explain why more are stopped in certain parts of the cell compared to others. 

<img width="657" height="426" alt="electric_field_stopp" src="https://github.com/user-attachments/assets/9c0df1c4-d9bc-43f0-b025-b5aba45aae63" />

<img width="676" height="417" alt="ez_z_500" src="https://github.com/user-attachments/assets/a3b638e6-c89a-40bc-8ea8-387f62f5738f" />

## Run Two 

Tried to add an offset parameter because from Henry's input file the electric field was placed half way along the cell by placing the electric field 0.75 of the cell length. And so suggested the offset shown below should work for the factors wanted. But when run it did not produce the correct placements as shown in the plot below. For 0.75 there was no output file produced. 

<details>

<summary>low_energy.g4bl</summary>

```
* produces a He-4 gas cell, with a degrader of chosen width and material 
* using a BLtrack file for the beam and has a simple solenoidal field
*
* creates a zntuple, timentuple, profile ntuple, and a beamlossntuple 

#physics muCool list=0 disable=Decay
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
param -unset cell_length=1000.0
param -unset cell_radius=40.0

# Gas constant cm3*atm/K/mol
param R=82.056

# mass and temperature of He-4
param MHe=4.002602
param He_temp=10

# 60 mbar, converted to atm 
param -unset Pressure=60/1013 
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

# electric field / MV/m
param -unset E_field_magnitude=0.1

param offset=$cell_start+$cell_length/4
param -unset factor=0.5
param -unset position=$offset+($cell_length*$factor)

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

************************Electric field*************************************************
# want to have an artifical spike in the electric field at position along the cell

fieldexpr E_forward length=$cell_length-($position-$cell_start) radius=$cell_radius Ez=$E_field_magnitude 

place E_forward z=$position

********************************Setting up the beam************************************

# more realistic beam
beam ASCII file=$beam_filename beamZ=-$cell_start nEvents=5000

particlecolor mu+=1,0,0

************************Setting up the tuples*****************************************

fieldntuple field file=field z=10,1010,10 format=ascii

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


```
param offset=$cell_start+$cell_length/4
param -unset factor=0.5
param -unset position=$offset+($cell_length*$factor)

************************Electric field*************************************************
# want to have an artifical spike in the electric field at position along the cell

fieldexpr E_forward length=$cell_length-($position-$cell_start) radius=$cell_radius Ez=$E_field_magnitude 

place E_forward z=$position
```

<img width="528" height="326" alt="ez_run_two" src="https://github.com/user-attachments/assets/08a17263-106e-4ef1-9dc0-214b2c0e7432" />


## Run Three

Found that the length of the fieldmap was not changed for the new offset parameter and so corrected this as shown below. But this still didn't put the electric fields in the correct place.

<details>
<summary>low_energy.g4bl</summary>

```
* produces a He-4 gas cell, with a degrader of chosen width and material 
* using a BLtrack file for the beam and has a simple solenoidal field
*
* creates a zntuple, timentuple, profile ntuple, and a beamlossntuple 

#physics muCool list=0 disable=Decay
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
param -unset cell_length=1000.0
param -unset cell_radius=40.0

# Gas constant cm3*atm/K/mol
param R=82.056

# mass and temperature of He-4
param MHe=4.002602
param He_temp=10

# 60 mbar, converted to atm 
param -unset Pressure=60/1013 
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

# electric field / MV/m
param -unset E_field_magnitude=0.1

param offset=$cell_start+$cell_length/4
param -unset factor=0.5
param -unset position=$offset+($cell_length*$factor)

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

************************Electric field*************************************************
# want to have an artifical spike in the electric field at position along the cell

fieldexpr E_forward length=$cell_length-($position-$offset) radius=$cell_radius Ez=$E_field_magnitude 

place E_forward z=$position

********************************Setting up the beam************************************

# more realistic beam
beam ASCII file=$beam_filename beamZ=-$cell_start nEvents=5000

particlecolor mu+=1,0,0

************************Setting up the tuples*****************************************

fieldntuple field file=field z=10,1010,10 format=ascii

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

```
# electric field / MV/m
param -unset E_field_magnitude=0.1

param offset=$cell_start+$cell_length/4
param -unset factor=0.5
param -unset position=$offset+($cell_length*$factor)

************************Electric field*************************************************
# want to have an artifical spike in the electric field at position along the cell

fieldexpr E_forward length=$cell_length-($position-$offset) radius=$cell_radius Ez=$E_field_magnitude 

place E_forward z=$position

```

<img width="686" height="419" alt="ez_run_three" src="https://github.com/user-attachments/assets/313f8517-c518-485e-883e-53f36972e708" />


## Run four

Changed the offset parameter in case it had been defined wrong but this didn't help solve the position of the electric field. 

```
param offset=$cell_start+$cell_length/2
param -unset factor=0.5
param -unset position=$offset+($cell_length*$factor)

************************Electric field*************************************************
# want to have an artifical spike in the electric field at position along the cell

fieldexpr E_forward length=$cell_length-($position-$offset) radius=$cell_radius Ez=$E_field_magnitude 

place E_forward z=$position
```

<img width="528" height="330" alt="ez_run_four" src="https://github.com/user-attachments/assets/f2df3db7-fd7d-4dde-a145-ed6afc1026ee" />


## Run five 

Wanted to check properly that could generate the field half way along the cell using the snippet below and as shown below the electric field appears to be placed correctly. 

```
************************Electric field*************************************************
# want to have an artifical spike in the electric field at position along the cell

fieldexpr E_forward length=$cell_length/2+$cell_start radius=$cell_radius Ez=$E_field_magnitude 

place E_forward z=$cell_start+(0.75*$cell_length)
```

<img width="519" height="322" alt="ez_run_five" src="https://github.com/user-attachments/assets/5f7e8cf3-ccfd-4513-9b07-f51ec92e1727" />

<img width="729" height="309" alt="stopping_distr_half_way_higherstops" src="https://github.com/user-attachments/assets/02b0c906-8615-4220-895d-033eced96f90" />

## Run six and seven 

When placing the electric field it is relative to the length of the fieldmap and not the volume it's being placed in and so to change the placement of the electric field the snippet below can be used. 

<details>
<summary>low_energy.g4bl</summary>

```
* produces a He-4 gas cell, with a degrader of chosen width and material 
* using a BLtrack file for the beam and has a simple solenoidal field
*
* creates a zntuple, timentuple, profile ntuple, and a beamlossntuple 

#physics muCool list=0 disable=Decay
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
param -unset cell_length=1000.0
param -unset cell_radius=40.0

# Gas constant cm3*atm/K/mol
param R=82.056

# mass and temperature of He-4
param MHe=4.002602
param He_temp=10

# 60 mbar, converted to atm 
param -unset Pressure=60/1013 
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

# electric field / MV/m
param -unset E_field_magnitude=0.1

param -unset factor=0.5
param -unset position=$cell_start+($cell_length*$factor)
param -unset field_len=$cell_length-($position-$cell_start)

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

************************Electric field*************************************************
# want to have an artifical spike in the electric field at position along the cell

fieldexpr E_forward length=$field_len radius=$cell_radius Ez=$E_field_magnitude 

place E_forward z=$position+$field_len/2

********************************Setting up the beam************************************

# more realistic beam
beam ASCII file=$beam_filename beamZ=-$cell_start nEvents=5000

particlecolor mu+=1,0,0

************************Setting up the tuples*****************************************

fieldntuple field file=field z=10,1010,10 format=ascii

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

```
# electric field / MV/m
param -unset E_field_magnitude=0.1

param -unset factor=0.5
param -unset position=$cell_start+($cell_length*$factor)
param -unset field_len=$cell_length-($position-$cell_start)

************************Electric field*************************************************
# want to have an artifical spike in the electric field at position along the cell

fieldexpr E_forward length=$field_len radius=$cell_radius Ez=$E_field_magnitude 

place E_forward z=$position+$field_len/2
```

This produced the plots show below, and now the electric fields are being placed in the correct place, but the fields don't seem to reach the end the cell and so added the cell start to the length in the next run as it was missing the last 10 mm of the cell. The plots from this run are shown at the bottom and seems to have fixed the field. 

<img width="950" height="598" alt="ez_run_6" src="https://github.com/user-attachments/assets/d4e9a774-07a5-410c-882d-54eeda350b6c" />

```
************************Electric field*************************************************
# want to have an artifical spike in the electric field at position along the cell

fieldexpr E_forward length=$field_len+$cell_start radius=$cell_radius Ez=$E_field_magnitude 

place E_forward z=$position+$field_len/2
```
<img width="1104" height="679" alt="ez_run7" src="https://github.com/user-attachments/assets/f59eb85f-02be-456b-adb3-f001c7a179d3" />

