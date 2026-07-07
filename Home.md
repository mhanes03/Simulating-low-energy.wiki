# Welcome to the Simulating-low-energy wiki!

This wiki contains simulations that attempt to build a frictional cooling scheme to produce low energy muons at ISIS. The aim is to produce a cooling cell with an efficiency of 1 % or above. The method developed has been to build a multi-stage system with three components as shown in the diagram below. These components are pre-moderation, frictional cooling and extraction.

<img width="908" height="262" alt="image" src="https://github.com/user-attachments/assets/072ddd45-6be5-4023-a908-d7e9a23e14aa" />

Pre-moderation attempts to take a surface muon beam and cool as many muons as possible to a few tens of keV. This is necessary so that the muons can be captured by the frictional cooling section, because muons can only be frictionally cooled when the stopping power is increasing with energy, corresponding to below 50 keV. This is shown in the stopping power as function of energy plot below. 

<img width="512" height="357" alt="image" src="https://github.com/user-attachments/assets/eca12927-24a0-452d-ad1f-4046fbee9220" />

To get the muons accepted by the frictional cooling three methods have been simulated : using low density materials, using DC electric fields and pulsed electric fields. 

## Simulation code 

To simulate the low energy interactions of the positive muons in helium gas G4Beamline was used with a low energy physics list called muCool. This was used to develop the muCool device. The physics processes used in this list are shown below with their energy cuts. The two processes added were low energy collision and charge exchange, which are elastic and inelastic processes.

<img width="613" height="447" alt="image" src="https://github.com/user-attachments/assets/be32c063-79f7-40db-95c8-ccbee1693af4" />

### Elastic and inelastic processes 

Below shows first the cross section of the competing processes taken from [13], which show that below 100 eV the dominant process is elastic collisions and charge exchange is dominant above 300 eV. The second plot is the stopping power as a function of kinetic energy comparing the stopping curve produced by the muCool code compared to the stopping curve produced by SRIM. This suggests the simulation code is a good approximation of the low energy collisions of positive muons in helium. 
 
<img width="373" height="263" alt="cross_section_data_scaled" src="https://github.com/user-attachments/assets/e84cff9a-caa2-40c4-9a4b-d8eb6b8d3782" />
<img width="373" height="263" alt="SRIM_modified_g4_stp" src="https://github.com/user-attachments/assets/ffea1533-fe48-481c-8bd6-6f91ad0fd966" />

## Development of tools 

### Optimiser 

The optimiser used was the scipy differential evolution optimiser [14], this is a stochastic population method. This technique goes through the steps shown below with the aim to minimise the function. The optimiser aims to minimise the number of muons not in the define low energy range in the hope to maximise the number in the range. 

* Each pass of the population it will mutate the candidate by mixing with other candidate solutions to create a trial candidate
* In the optimisation used the 'best1bin' strategy which mutates the candidate using $b' = b_{0} + mutation*\left(pop[rand_{0}] - population[rand_{1}]\right)$
* In this method two members of the population are randomly chosen and their difference is used to mutate the best member given by $b_{0}$
* A trial vector is then created, a randomly chosen ith parameter and the trial is either taken from b' or the original candidate. The choice between b' and the original is decided by generating a random number between 0 and 1.
* If the random number is less than the recombination constant then parameters from b' are used

To carry out this optimisation need to have a function to optimise around and a set of bounds to hold the values over which will be changed. The function used in these simulations was the G4Beamline simulation, the bounds can be defined as below. 

```python
bounds = [(0.5, 1), (0.01, 0.03)]
```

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

## Main tools 

To carry out the simulations and optimisations different tools were developed. 

* [Bash scripts for looping over values](https://github.com/mhanes03/Simulating-low-energy/wiki/Tools-%E2%80%90-bash)
* [Using awk](https://github.com/mhanes03/Simulating-low-energy/wiki/Awk-MVP)
* [Python optimiser](https://github.com/mhanes03/Simulating-low-energy/wiki/Optimising)
* [SRIM/TRIM to G4 and back again](https://github.com/mhanes03/Simulating-low-energy/wiki/Making-TRIM.dat-file-and-converting-a-TRANSMIT-file-to-a-BLTrack-file)
* [Gnuplot](https://github.com/mhanes03/Simulating-low-energy/wiki/Gnuplot)
* [Python plotting](https://github.com/mhanes03/Simulating-low-energy/wiki/Python-plotting)
* [Different input files]()
* [Femm](https://github.com/mhanes03/Simulating-low-energy/wiki/FEMM)
* [Paschen calculator](https://github.com/mhanes03/Simulating-low-energy/wiki/Paschen-calculator)
