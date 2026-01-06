## Simulating the mylar helium sandwich in SRIM

## Just the 0.92 mm degrader 

* Simulated just the initial degrader first to see how how it compares to G4beamline, this produced the distribution shown below 
* Calculated using TRIM, with 9999 muons all with energy 4 MeV initially 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/7c20b376-08b0-4436-b278-ee97a62c0a30" />

* When looking at different degraders previously looked at between 0.7, 0.8 and 0.9 mm for mylar because this seemed the most promising range. And so plotted the distributions for each of these thicknesses for 4 MeV pencil beam in both G4beamline and TRIM to see how they differ. 

### G4beamline 
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/4dd69c82-c366-4cea-a572-89643f2cb929" />

### TRIM calculation 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/abedb840-d8f3-477f-9484-14ab846b9af3" />

## Degrader and helium 

<img width="600" height="259" alt="image" src="https://github.com/user-attachments/assets/2a44cd7d-f260-43ed-9cbb-bf4b77c6279d" />

* The distribution after the degrader and 500 mm of helium is shown below, this was just with a pencil beam at 4 MeV 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/bc71ecee-0d45-4fdc-b487-972ac85fa822" />

* When using the TRIM.dat file for this it produced a very similar distribution shown below
* The main difference is that it is more left leaning than when only 4 MeV was used

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/20ac42ce-4739-4b86-aefe-70c9cc2c253b" />


## Whole sandwich 

* Simulated mylar and helium as shown in the diagram below in SRIM
* This shifted the distribution significantly left compared to before 

<img width="583" height="259" alt="image" src="https://github.com/user-attachments/assets/6b475fed-274e-42d0-b850-2cffb1296ceb" />

* Below shows the diagram shown above using a TRIM.dat file that had a 2 % on the energy with the mean being 4 MeV 
* Comparing the distribution to before the degrader can see that the degrader lowered the mean down from ~ 0.8 MeV to ~ 0.6 MeV 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/40d8afea-3d71-4702-9afe-0694f61e60f2" />

To estimate the thickness of mylar needed to lose 0.76 MeV from 0.8 MeV so the resulting muons would be at an energy ~ 40 keV the thickness was estimated to be 60 microns. The stopping power was estimated to be ~ $90 \ MeV \ cm^2/g$. But when running this through TRIM replacing the 50 microns with the 60 microns there were no muons transmitted through the last degrader. 