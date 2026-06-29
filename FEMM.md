# Using Femm

Want to try and simulate a conical magnetic field, so will try to make a conical solenoid in Femm. Carried out the tutorial found at : https://www.femm.info/doku/doku.php?id=MagneticsTutorial 

## First attempt at making conical field in Femm

* Wanted to check that could first get the field to work and so didn't choose dimensions carefully 
* Plotted points at (10, 50) (40, 50) and (20, -50) (30, -50) with the problem set to axisymetric so it is (r,z)
* This was in the hope of having an initial radius of 15 mm and a final radius of 5 mm with a length of 100 mm, below shows the points together. Chose to do 1000 turns and 18AWG copper wire for the coils because this was what was used in the tutorial for a normal solenoid 

<img width="460" height="867" alt="image" src="https://github.com/user-attachments/assets/997c9707-04fa-4eca-92ef-8bbb2c9587a4" />

### Plotting the density plot 

<img width="442" height="867" alt="image" src="https://github.com/user-attachments/assets/6fd2ab42-d7bb-494a-a674-6102914d5ad9" />

<img width="287" height="452" alt="image" src="https://github.com/user-attachments/assets/a4b37f0a-a46c-4906-b206-5bdbfc606c2f" />

## Outputting the field map 

Found this forum answer about exporting the field maps : https://www.particleincell.com/2012/femm-export/ 

Think it makes sense to take the script shown in the link above and modify it so it directly makes the output file in the format for G4Beamline 

## G4Beamline field map format 

<img width="450" height="505" alt="image" src="https://github.com/user-attachments/assets/2500a2f5-fba9-4443-b2d3-e66acacb4680" />

