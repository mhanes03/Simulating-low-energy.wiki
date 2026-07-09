# Welcome to the Simulating-low-energy wiki!

This wiki contains explanations and details of the general tools developed to carry out the simulations, which can be adapted to other uses. Below describes the main tools and an overview of the project. 

## Main tools 

* [Bash scripts for looping over values](https://github.com/mhanes03/Simulating-low-energy/wiki/Tools-%E2%80%90-bash)
* [Using awk](https://github.com/mhanes03/Simulating-low-energy/wiki/Awk-MVP)
* [Python optimiser](https://github.com/mhanes03/Simulating-low-energy/wiki/Differential-evolution-optimiser)
* [SRIM/TRIM to G4 and back again](https://github.com/mhanes03/Simulating-low-energy/wiki/Making-TRIM.dat-file-and-converting-a-TRANSMIT-file-to-a-BLTrack-file)
* [Gnuplot](https://github.com/mhanes03/Simulating-low-energy/wiki/Gnuplot)
* [Python plotting](https://github.com/mhanes03/Simulating-low-energy/wiki/Python-plotting)
* [Different input files]()
* [Femm](https://github.com/mhanes03/Simulating-low-energy/wiki/How-to-get-fieldmap-from-FEMM)
* [Paschen calculator](https://github.com/mhanes03/Simulating-low-energy/wiki/Paschen-calculator)
* [Useful bash commands](https://github.com/mhanes03/Simulating-low-energy/wiki/Useful-bash-commands)

## Project details 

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

Further details on how the code works can be found [here](https://github.com/mhanes03/Simulating-low-energy/wiki/How-the-muCool-code-works)


