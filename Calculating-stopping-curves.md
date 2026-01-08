## Calculating stopping curves in G4beamline versus SRIM

## SRIM

Tried to find the values for the stopping curve by using the find ion stopping and range tables and first range function in SRIM for muons in mylar between 0.01 keV to 4 MeV. Simulating muons by changing the mass of the hydrogen ions. These produced the curves shown below, for the helium stopping curve the electronic and nuclear contributions for the stopping power were over certain energy ranges because from thesis was able to get a plot of the cross section for the different processes. For other materials haven't been able to find the cross section contributions so have left them over the whole energy range. 

## Mylar 

* The curve shown below is stopping curve calculated from SRIM between 0.01 keV and 4 MeV 


<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/7b5035d7-6211-4e6f-b052-fc8730ba67ea" />

## Copper 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/e6213e7b-36b7-4246-86cb-653ea568039f" />

## Tungsten 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/bab6a8ca-6410-4dbe-b111-b4178f6bc18d" />

## Graphite 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/b679e4a9-acf8-4335-bf47-fce7ddfdc781" />


## Helium 

* This matches the stopping curve for helium generated in the thesis from SRIM 
* The first curve shows the stopping curve but with stopping power from both processes over the whole energy range, whereas the second has the one using the cross sections for each of the processes

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/a1e8b92e-95d9-4c73-9fad-6a2d103585ba" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/55e99f52-e2fc-4480-b824-de70164124fa" />

## Neon

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/9605a327-2e99-4e24-adc2-19caeef69186" />


## G4 beamline 

## Mylar 

* To create the stopping curve using G4beamline will sample different pencil beams for different thicknesses of mylar 
* Then using a python script to calculate the stopping power for each energy and thickness to see they match

The bash script for the energy ranges is shown below as well as the python script 

<details>

<summary>sample_below_1keV.sh</summary>


```bash
## Between 10 eV and 200 eV in steps of 10 eV

for energies in $(seq 1E-5 1E-5 2E-4)
do 

    mkdir $energies 
    cd $energies

    thickness="0.001 0.01 0.1"

   for thickness_val in $thickness
   do 
      # makes directory for pressure
      mkdir $thickness_val

      # coping the input file into the directory corresponds to thickness being run
      cp ../input.g4bl ./$thickness_val

      # moves into the directory for thickness being sampled
      cd $thickness_val

      # prints the current working directory
      pwd 

      # prints which thickness the simulation is being run with 
      echo "Running simulation for thickness and energy = "$thickness_val 'mm' $energies 'MeV'

      # runs simulation in the correct thickness directory
      apptainer run --app g4blmpi ~/g4blmpi_muoncooling_20250821.sif 16 input.g4bl degrader_thickness=$thickness_val Ek=$energies > g4_out

      mkdir zntuples
      mv Z* ./zntuples

      # move to previous directory
      cd ..

    done 

    cd ..

done 



```


</details>


<details>

<summary>calc_stopping.py</summary>

```python
import numpy as np 

mass_density = change_mass_density
thickness = change_thickness
input_energy = change_energy
initial_muons = 10000

# opens new file for data to be written to 
open('stopping_power.txt', 'x')

file = 'Z10.txt'
x,y,z,Px,Py,Pz,t,PDGid,EventID,TrackID,ParentID,Weight,Bx,By,Bz,Ex,Ey,Ez,ProperTime,PathLength,PolX,PolY,PolZ,InitX,InitY,InitZ,InitT,InitKE= np.loadtxt(file, unpack=True)
  
# finds the mean and the average value 
P = (Px**2 + Py**2 + Pz**2)

P = P[~np.isnan(P)]
#P_mean = np.mean(P)

P_mean = np.sum(P)/initial_muons
E_mean = P_mean/(2*105.66)


#z = z[~np.isnan(z)]
number_of_muons = len(P)

dE = input_energy - E_mean

stopping_power = dE/(mass_density*(thickness/10))

# writes the values to file
with open('stopping_power.txt', 'a') as f:
  f.write(str(input_energy) + ' ' + str(E_mean) + ' ' + str(stopping_power) + ' ' + str(number_of_muons) + '\n')

f.close()


```


</details>


<details>

<summary>find_stopping.sh</summary>


```bash

mass_density=1.38

energy="0.0020 0.0019 0.0018 0.0017 0.0016 0.0015 0.0014 0.0013 0.0012 0.0011 0.00100 0.00090 0.00080 0.00075 0.00070 0.00065 0.00060 0.00055 0.00050 0.00045 0.00040 0.000375 0.000350 0.000325 0.000300 0.000275 0.000250 0.000225 0.00020 0.00019 0.00018 0.00017 0.00016 0.00015 0.00014 0.00013 0.00012 0.00011 0.00010"

sed 's/change_mass_density/'"$mass_density"'/g' ~/python/find_stopping.py > ./find_stopping.py 

pwd

for energies in $energy
do 

    cd $energies

    pwd

    sed 's/change_energy/'"$energies"'/g' ../find_stopping.py > ./find_stopping.py 

    thickness="0.001 0.01 0.1"

   for thickness_val in $thickness
   do 

     cd $thickness_val

     pwd

     rm stopping_power.txt

     sed 's/change_thickness/'"$thickness_val"'/g' ../find_stopping.py > ./find_stopping.py 
	 
	   cd zntuples

     pwd

	   rm stopping_power.txt

	   python3 ../find_stopping.py

	   cd ../..


    done 

    cd ..

done 

```


</details>

Between 100 eV and 2 keV the stopping curve produced by each thickness is shown below, and can see that each do not match this suggests that the way it is calculated may be wrong. But it may also be because of how less than 1 keV are treated by G4beamline, because when the muons are less than 1 keV they have a large mean free path. This could explain why the energy loss is the same for each thickness, even though for larger thicknesses the energy loss should be larger as it goes through more material. Each of the thicknesses also have the same number of muons surviving 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/ea167456-4cf0-4161-b657-9275fb58aa2a" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/da326001-16ed-4f0e-919d-7d69bbc46ad1" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/b9b14c70-f847-49d1-8d72-26e50a7c6cbb" />

