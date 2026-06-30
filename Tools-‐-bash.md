# Bash scripts 

Below are the three ways used to loop over different variables to carry out parameter searches, the first uses a do loop over a range of values, and the second loops over values in a list. The list is advantageous when the step is not constant between parameters. The last script is to loop over two values at the same to do different combinations of values for the simulations. 

## Single do loop 

```bash
# !/bin/sh

for var in $(seq 0.01 0.01 1)
do 
    # makes directory for thickness
    mkdir $var

    # coping the input file into the directory corresponds to thickness being run
    cp input.g4bl ./$var

    # moves into the directory for thickness being sampled
    cd $var

    # prints the current working directory
    pwd 

    # runs simulation in the correct thickness directory
    apptainer run --app g4blmpi ~/g4blmpi_muoncooling_20250821.sif 16 input.g4bl  degrader_thickness=$var > g4_out

    # prints which thickness the simulation is being run with 
    echo "Running simulation for variable = "$var

    # move to previous directory
    cd ..

done 

```


## Single do loop over a list of values 

This loops over the values in the list defined before the do loop 

```bash
   variable="6 60 18 42"

   for var in $variable
   do 
      # makes directory for pressure
      mkdir $var

      # copying the input file into the directory corresponds to thickness being run
      cp ../input.g4bl ./$var

      # moves into the directory for thickness being sampled
      cd $var

      # prints the current working directory
      pwd 

      # prints which thickness the simulation is being run with 
      echo "Running simulation for variable = "$var

      # runs simulation in the correct thickness directory
      apptainer run --app g4blmpi ~/g4blmpi_muoncooling_20250821.sif 16 input.g4bl Pressure=$var > g4_out

      # puts zntuple data together
      mkdir zntuples
      mv Z* ./zntuples

      # move to previous directory
      cd ..

    done 

```

## Nested sampling 

This shows sampling two values one using a loop to sample over the values and the other using a list to sample over specific values

```bash
for var1 in $(seq 0.02 0.02 0.1)
do 

    mkdir $var1
    cd $var1

    variables="6 60 18 42"

   for var2 in $variables
   do 
      # makes directory for variable 2
      mkdir $var2

      # copying the input file into the directory corresponds to thickness being run
      cp ../input.g4bl ./$var2

      # moves into the directory for thickness being sampled
      cd $var2

      # prints the current working directory
      pwd 

      # prints which thickness the simulation is being run with 
      echo "Running simulation for pressure and E-field = "$var2 'mbar' $var1 'MV/m'

      # runs simulation in the correct thickness directory
      apptainer run --app g4blmpi ~/g4blmpi_muoncooling_20250821.sif 16 input.g4bl Pressure=$var2/1013 E_field_magnitude=$var1 > g4_out

      # puts zntuple data together
      mkdir zntuples
      mv Z* ./zntuples

      # move to previous directory
      cd ..

    done 

    cd ..

done 

```
