# Changing density and electric field 

Wanted to see how changing the electric field and density of the helium impacted how equilibrium was reached and so from source [1] wanted to recreate the plot shown below for different densities and electric fields. 

<img width="997" height="808" alt="image" src="https://github.com/user-attachments/assets/d1ada082-ec98-416c-a13c-0b7243475246" />



## Run one 

<details>
<summary>sample_val.sh</summary>

```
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

* Pressures = 6, 60, 18, 42 mbar
* Input energy = 500 eV 

<img width="515" height="361" alt="image" src="https://github.com/user-attachments/assets/258f930c-0b4f-4c7e-a8bd-227999422e30" />


## Run two 

<details>
<summary>sample_val.sh</summary>

```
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

* Pressures = 0.2, 2, 0.6, 1.5 mbar
* Input energy = 500 eV 

<img width="510" height="355" alt="image" src="https://github.com/user-attachments/assets/044251cc-f60d-4aa5-869c-b8918fcdab74" />



