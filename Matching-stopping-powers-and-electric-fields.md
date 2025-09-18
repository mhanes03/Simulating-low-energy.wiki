# Matching stopping powers and electric fields

To find the electric field that corresponds to a particular stopping power used the equations shown below, where $E$ was the electric field in $M V/m$, $\rho$ was the density of helium in the gas cell in $g/cm^3$ and $S$ was the stopping power in $MeV cm^2/g$. For run one and two the corresponding electric was found for stopping powers 50 and 1000 $MeV cm^2/g$. 

$E = S \rho \times 100$

## Run one 
This run was done for a pressure of $60 \ mbar$, and temperature $10 \ K$ this corresponded to electrics fields : $E = 1.45 , \ 28.89 \ MV/m$ calculated using the equation shown above. The bash script used to carry this simulation is shown below 

<details>
<summary>sample_stp.sh</summary>

```bash
# !/bin/bash

electric_fields="1.445 28.891"

for electric in $electric_fields
do

    # makes directory for stopping power
    mkdir $electric

    # moves into the directory for stopping power being sampled
    cd $electric

    # coping the input file into the directory corresponds to stopping power being run
    cp -r ../low_energy.g4bl ../BEAM_100K.txt .

    # prints the current working directory
    pwd 

    # prints which radiusthe simulation is being run with 
    echo "Running simulation for electric field = "$electric 

    # runs simulation in the correct radius directory
    apptainer run --app g4blmpi ~/g4blmpi_muoncooling_20250821.sif 16 low_energy.g4bl E_field_magnitude=$electric > g4_out

    # move to previous directory
    cd ..
done
```


</details>

## Run two 
This run was done for a pressure of $50 \ mbar$, and temperature $10 \ K$ this corresponded to electrics fields : $E = 1.20 , \ 24.08 \ MV/m$ calculated using the equation shown above. The bash script used for this simulation is shown below. 

<details>
<summary>sample_stp_two.sh</summary>

```bash
# !/bin/bash

electric_fields="1.204 24.076"

for electric in $electric_fields
do

    # makes directory for stopping power
    mkdir $electric

    # moves into the directory for stopping power being sampled
    cd $electric

    # coping the input file into the directory corresponds to stopping power being run
    cp -r ../low_energy.g4bl ../BEAM_100K.txt .

    # prints the current working directory
    pwd 

    # prints which radiusthe simulation is being run with 
    echo "Running simulation for electric field = "$electric 

    # runs simulation in the correct radius directory
    apptainer run --app g4blmpi ~/g4blmpi_muoncooling_20250821.sif 16 low_energy.g4bl E_field_magnitude=$electric > g4_out

    # move to previous directory
    cd ..
done
```


</details>