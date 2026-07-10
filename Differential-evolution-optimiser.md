## Optimiser 

The optimiser used was the scipy differential evolution optimiser [14], this is a stochastic population method. This technique goes through the steps shown below with the aim to minimise the function. The optimiser aims to minimise the number of muons not in the defined low energy range in the hope to maximise the number in this range. 

* Each pass of the population it will mutate the candidate by mixing with other candidate solutions to create a trial candidate
* In the optimisation used the 'best1bin' strategy which mutates the candidate using $b' = b_{0} + mutation*\left(pop[rand_{0}] - population[rand_{1}]\right)$
* In this method two members of the population are randomly chosen and their difference is used to mutate the best member given by $b_{0}$
* A trial vector is then created, a randomly chosen ith parameter and the trial is either taken from b' or the original candidate. The choice between b' and the original is decided by generating a random number between 0 and 1.
* If the random number is less than the recombination constant then parameters from b' are used

To carry out this optimisation need to have a function to optimise around and a set of bounds to hold the values over which will be changed. The function used in these simulations was the G4Beamline simulation, the bounds can be defined as below. 

```python
bounds = [(0.5, 1), (0.01, 0.03)]
```

## How the script is structured 

The optimiser works by making the trial solutions and compares these to the best solution, and once it has found the best solution it will finish. This means in the script you need bounds to optimise around and a function that these bounds are for. 

<img width="646" height="899" alt="Untitled Diagram drawio" src="https://github.com/user-attachments/assets/8952fd74-602b-433f-bce0-5129455f259f" />

In this script the function was a python function that contained the g4bl solution being run and the output from this simulation was the number of muons not in the desired range, it was this number that the optimiser wanted to optimise, in the hope it would maximise the number in the range. 

### To change the variables that are optimised

To change which parameter and how many parameters are optimised you need to change the bounds parameter. The number of parameters would be changed by adding more entries to the list. To change which parameter you want to optimise you will define the range you want to optimise over in the bounds list and then when calling the g4 simulation you can change the value as shown below, which is the normal way to change the value of a parameter in the command line. The only thing you need to check is that the parameter you want to optimise is defined in the input file using param -unset and not just param. 

```python
voltage = bounds[0]*paschen(a, b, p*d)
voltage = voltage/(d*1e-2)

density = bounds[1]*1.6E-4

g4_calc = subprocess.Popen(fr'apptainer run --app g4blmpi ~/g4blmpi_muoncooling_20250821.sif 16 input.g4bl E_field_magnitude={voltage} He_density={density} > g4_out', shell=True)
```
Initially the criteria was set to minimise the number of muons above 5 keV because it was assumed these would be captured by the frictional cooling regime. But after running this criteria found that it was scoring parameters that stopped a lot of muons well. To reduce this introduced an energy range for the optimiser. This is detailed below : 
[Change of criteria](https://github.com/mhanes03/Simulating-low-energy/wiki/Changing-the-criteria-for-a-captured-muon)

The initial introduction of the optimiser is shown below :  
[Introduction of the optimiser](https://github.com/mhanes03/Simulating-low-energy/wiki/Optimising)

The testing of the two criteria is shown below : [Old criteria](https://github.com/mhanes03/Simulating-low-energy/wiki/Testing-optimiser) and the [New criteria](https://github.com/mhanes03/Simulating-low-energy/wiki/Testing-optimiser-with-different-criteria). 

For optimising only the voltage using the Paschen factor can be found [here](https://github.com/mhanes03/Simulating-low-energy/wiki/Optimising-only-voltage). 

For optimising density and voltage can be found [here](https://github.com/mhanes03/Simulating-low-energy/wiki/Optimising-voltage-and-density)

For optimising the pulsed field timings can be found [here](https://github.com/mhanes03/Simulating-low-energy/wiki/Optimise-timings)

For optimising the pulsed field timings and pressure of helium gas can be found [here](https://github.com/mhanes03/Simulating-low-energy/wiki/Optimise-timings-and-pressure)

For optimising the pulsed field magnitude values can be found [here](https://github.com/mhanes03/Simulating-low-energy/wiki/Optimise-timings-and-field-magnitudes)

### Things to check if you run any of the python scripts : 

1. The paths are correct to your directory (snippet below shows the occurrences of the path you need to check is right for your directory)

```python 
path = fr'/mnt/ceph/home/mh1163604/experiment/optimise_4cm_200/different_pressures_optimisations/125mbar/volt_{str(volt)}'
path_main = '/mnt/ceph/home/mh1163604/experiment/optimise_4cm_200/different_pressures_optimisations/125mbar/'

if os.path.getsize(fr'/mnt/ceph/home/mh1163604/experiment/optimise_4cm_200/different_pressures_optimisations/125mbar/volt_{str(volt)}/{file}') == 121 :
```

2. That you have the [bash script](https://github.com/mhanes03/Simulating-low-energy/blob/main/bash/copy_files.sh) that copies the files, and that you have the files. The files in the bash script were the beam file, input file and the magnetic field map, and so these are relevant to your simulation. Also can just remove the files from the script if you don't want a beam or fieldmap file. Also make sure that the path for calling bash script is correct for where your bash script is. 

```bash
cp ../beam.txt .
cp ../input.g4bl .
cp ../HIFI_2D_symm.BLFieldMap .

```
```python
bash = subprocess.Popen('bash ~/bash/copy_files.sh', shell=True)
```

3. The bounds are the range that you want to explore, this is outside of the function. 

```python
# bounds controls what parameters are optimised 
bounds = [(0.5,0.9)]
```

4. Make sure that in your input file the parameter you have as the bounds is set as param -unset and not just param otherwise you won't be able to change it. So make sure any of the parameters in the snippet below have been set correctly in the input file. 

```
g4_calc = subprocess.Popen(fr'apptainer run --app g4blmpi ~/g4blmpi_muoncooling_20250821.sif 16 input.g4bl E_field_magnitude={bounds[0]} > g4_out', shell=True)
```

5. The distance value used in the script 