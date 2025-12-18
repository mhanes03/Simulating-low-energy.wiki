## Calculating stopping curves in G4beamline versus SRIM

## SRIM

Tried to find the values for the stopping curve by using the find ion stopping and range tables and first range muons in mylar between 0.01 keV to 4 MeV. 

## Mylar 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/7b5035d7-6211-4e6f-b052-fc8730ba67ea" />



## Helium 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/a1e8b92e-95d9-4c73-9fad-6a2d103585ba" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/55e99f52-e2fc-4480-b824-de70164124fa" />


## G4 beamline 

* To create the stopping curve using G4beamline will sample different pencil beams for different thicknesses of mylar 
* Then using a python script calculate the stopping power for each energy, and average the value of the stopping power from each of the thicknesses to try and get a more accurate value for stopping power
