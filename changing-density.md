# Changing density and electric field 

Wanted to see how changing the electric field and density of the helium impacted how the equilibrium energy was reached and so from source [1] wanted to recreate the plot shown below for different densities and electric fields. This source was about a frictional cooling demonstration performed on protons and so the energy value reached for these densities and electric field will be larger than what the muons will achieve in runs one and two. Run one and two are the same except they are run at two different temperatures - run one being 10 K and run two being 290 K- this was to see if changing the temperature changed the results.

<img width="600" height="480" alt="image" src="https://github.com/user-attachments/assets/d1ada082-ec98-416c-a13c-0b7243475246" />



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
param He_temp=10

# 60 mbar, converted to atm 
param -unset Pressure=5/1013 
param He_density=($Pressure*$MHe)/($R*$He_temp)

*****************************Fields*************************************************

# magnetic fields
param sol_inner_R=$cell_radius+0.1 
param sol_outer_R=$sol_inner_R+2

# electric field / MV/m
param -unset E_field_magnitude=6.25e-3

param -unset factor=0.0
param -unset position=$cell_start+($cell_length*$factor)
param -unset field_len=$cell_length-($position-$cell_start)

****************************Placing the gas cell*************************************

# define He-4 gas at some density and temperature
material He Z=2 A=$MHe state=g density=$He_density temperature=$He_temp pressure=$Pressure

# creating the gas cell and placing the cell
tubs gas_cell outerRadius=$cell_radius length=$cell_length material=He color=0,1,0
place gas_cell z=$cell_start+($cell_length/2) 

*****************************Fields****************************************************

************************Electric field*************************************************
# want to have an artifical spike in the electric field at position along the cell

fieldexpr E_forward length=$field_len+$cell_start radius=$cell_radius Ez=$E_field_magnitude 

place E_forward z=$position+($field_len/2)

********************************Setting up the beam************************************

# mean momentum value chosen for Gaussian beam
param Ek=5e-4 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-$cell_length+10 sigmaX=0 sigmaY=0 meanMomentum=$P sigmaP=0.*$P nEvents=10000 particle=mu+

************************Setting up the tuples*****************************************

fieldntuple field file=field z=10,1010,10 format=ascii

**************************zntuple*****************************************************

zntuple zloop=$cell_start:($cell_start+$cell_length):10 format=asciiExtended

***********************beamlossntuple trace profile***********************************

beamlossntuple $He_density filename=beamloss require=(z>$cell_start&&z<$cell_start+$cell_length&&(Pz*Pz+Py*Py+Px*Px)<0.0000000001&&PDGid==-13&&(x*x+y*y<$cell_radius*$cell_radius)) format=asciiExtended

profile filename=profile.txt particle=mu+ zloop=-$cell_start:($cell_start+$cell_length):10 coordinates=centerline

*****************************timentuples***********************************************

do tim 0 1000
  timentuple time_output file=time_output time=$tim format=asciiExtended referenceParticle=1
enddo 
```



</details>


<details>
<summary>sample_val.sh</summary>

```bash
# !/bin/sh


for electric in $(seq 20 20 100)
do 

    mkdir $electric 
    cd $electric

    pressures="0.2 2 0.6 1.5"

   for pressure in $pressures
   do 
      # makes directory for pressure
      mkdir $pressure

      # coping the input file into the directory corresponds to thickness being run
      cp ../input.g4bl ./$pressure

      # moves into the directory for thickness being sampled
      cd $pressure

      # prints the current working directory
      pwd 

      # prints which thickness the simulation is being run with 
      echo "Running simulation for pressure and E-field = "$pressure 'mbar' $electric 'kV/m'

      # runs simulation in the correct thickness directory
      apptainer run --app g4blmpi ~/g4blmpi_muoncooling_20250821.sif 16 input.g4bl Pressure=$pressure/1013 E_field_magnitude=$electric*1e-3 > g4_out.txt

      mkdir zntuples
      mv Z* ./zntuples

      # move to previous directory
      cd ..

    done 

    cd ..

done 
```


</details>

T = 10 K 

For run one the following pressures corresponded to the densities specified in the plot shown above from [1], these values were used to create the plot shown below. The plot shows the same trend as above that as the density of the helium increases the equilibrium energy reached for the same electric field is lowered. This may be because the stopping power of the gas is inversely proportional to the density of the gas and so for the same electric field two densities experience different stopping powers which may be lower if the density is high. 

* Pressures = 0.2, 2, 0.6, 1.5 mbar
* Input energy = 500 eV 

<img width="501" height="370" alt="image" src="https://github.com/user-attachments/assets/c522b8c9-52e6-4e49-8b65-a7573438bd75" />

The scripts used for plotting are shown below 

<details>
<summary>find_energy.sh</summary>

```bash
# !/bin/sh

for i in $(seq 20 20 100)
do 

   cd $i 
	
   sed 's/change_this/'"$i"'/g' ../../avg_energy.py > ./avg_energy.py 

   pressures="0.2 2 0.6 1.5"

   for pressure in $pressures
   do  

      cd $pressure

      sed 's/and_this/'"$pressure"'/g' ../avg_energy.py > ./avg_energy.py

      python3 avg_energy.py >> ../../energy.txt

      cd ..

    done 

    cd ..

done 

awk '$3 == 0.2' energy.txt > 0.2.txt 

awk '$3 == 2' energy.txt > 2.txt 

awk '$3 == 0.6' energy.txt > 0.6.txt 

awk '$3 == 1.5' energy.txt > 1.5.txt 

```

</details>


<details>
<summary>avg_energy.py</summary>

```python
import numpy as np 

volt = change_this

P = and_this

Z,N,meanX,sigmaX,meanY,sigmaY,emitX,emitY,emitTrans,betaX,betaY,betaTrans,alphaX,alphaY,alphaTrans,meanP= np.loadtxt('profile.txt', unpack=True)

E = (meanP[-1]**2)/(2*105.66)

print(E, volt, P)
```


</details>

## Run two 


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
param -unset E_field_magnitude=6.25e-3

param -unset factor=0.0
param -unset position=$cell_start+($cell_length*$factor)
param -unset field_len=$cell_length-($position-$cell_start)

****************************Placing the gas cell*************************************

# define He-4 gas at some density and temperature
material He Z=2 A=$MHe state=g density=$He_density temperature=$He_temp pressure=$Pressure

# creating the gas cell and placing the cell
tubs gas_cell outerRadius=$cell_radius length=$cell_length material=He color=0,1,0
place gas_cell z=$cell_start+($cell_length/2) 

*****************************Fields****************************************************

************************Electric field*************************************************
# want to have an artifical spike in the electric field at position along the cell

fieldexpr E_forward length=$field_len+$cell_start radius=$cell_radius Ez=$E_field_magnitude 

place E_forward z=$position+($field_len/2)

********************************Setting up the beam************************************

# mean momentum value chosen for Gaussian beam
param Ek=5e-4 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-$cell_length+10 sigmaX=0 sigmaY=0 meanMomentum=$P sigmaP=0.*$P nEvents=10000 particle=mu+

************************Setting up the tuples*****************************************

fieldntuple field file=field z=10,1010,10 format=ascii

**************************zntuple*****************************************************

zntuple zloop=$cell_start:($cell_start+$cell_length):10 format=asciiExtended

***********************beamlossntuple trace profile***********************************

beamlossntuple $He_density filename=beamloss require=(z>$cell_start&&z<$cell_start+$cell_length&&(Pz*Pz+Py*Py+Px*Px)<0.0000000001&&PDGid==-13&&(x*x+y*y<$cell_radius*$cell_radius)) format=asciiExtended

profile filename=profile.txt particle=mu+ zloop=-$cell_start:($cell_start+$cell_length):10 coordinates=centerline

*****************************timentuples***********************************************

do tim 0 1000
  timentuple time_output file=time_output time=$tim format=asciiExtended referenceParticle=1
enddo 
```



</details>

<details>
<summary>sample_val.sh</summary>

```bash
# !/bin/sh


for electric in $(seq 20 20 100)
do 

    mkdir $electric 
    cd $electric

    pressures="6 60 18 42"

   for pressure in $pressures
   do 
      # makes directory for pressure
      mkdir $pressure

      # coping the input file into the directory corresponds to thickness being run
      cp ../input.g4bl ./$pressure

      # moves into the directory for thickness being sampled
      cd $pressure

      # prints the current working directory
      pwd 

      # prints which thickness the simulation is being run with 
      echo "Running simulation for pressure and E-field = "$pressure 'mbar' $electric 'MV/m'

      # runs simulation in the correct thickness directory
      apptainer run --app g4blmpi ~/g4blmpi_muoncooling_20250821.sif 16 input.g4bl Pressure=$pressure/1013 E_field_magnitude=$electric*1e-3 > g4_out

      mkdir zntuples
      mv Z* ./zntuples

      # move to previous directory
      cd ..

    done 

    cd ..

done 
```


</details>

T = 290 K 

* Pressures = 6, 60, 18, 42 mbar
* Input energy = 500 eV 


The plot of the electric field applied versus mean equilibrium reached for different densities for higher temperature demonstrates the same behaviour as 10 K, with only small deviations at the higher density values. But the plot also shows that as the density increases the equilibrium energy reached decreases. 

<img width="513" height="378" alt="image" src="https://github.com/user-attachments/assets/dc22185f-6551-4e5c-89a8-b93702c84556" />


## Run three

As the previous runs used the values for protons decided to try using values that may get higher kinetic energy values for muons and so sampled the pressures : 0.5, 5, 50, 100 mbar for electric fields 20 to 100 kV/m in steps of 20 kV/m.

<img width="410" height="289" alt="image" src="https://github.com/user-attachments/assets/db6834d4-55fd-4313-add4-b46b08e320b8" />


<img width="398" height="287" alt="image" src="https://github.com/user-attachments/assets/0ffc4fd0-3326-4927-a015-00ceb4630f79" />
