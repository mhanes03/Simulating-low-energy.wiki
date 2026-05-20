## Mylar and aluminium available 

| Material | Mass (mg) | Area (cm $^{2}$ ) | Thickness (mm) |
| -------- | -------- | ----- | --- |
| Mylar - thick  | 280 | 16 | 0.127 |
| Mylar - thin | 92 | 16 | 0.0416 |
| Aluminium | 59 | 16 | 0.0137 |

## Different mylar thicknesses 

* Limited the thickness of aluminium to the thickness we have available which is ~ 13.7 microns and will sample different mylar thicknesses 
* First tried finding the mylar thickness that would be needed to have the same areal density as the previous set up (0.2 mm of Al and 0.7 mm of mylar) which was ~ 1 mm of mylar. This was using mass density 1.38 g/cm $^{2}$ for mylar and 2.7 g/cm $^{2}$.
* Then to see if another thickness was better sampled between 0.9 to 1.2 mm in steps of 0.05 mm 
* So that the simulations didn't take too long ran them in g4bl and then will check the optimal with TRIM to see if get the same output, and will run 100,000 muons 

### Efficiencies of each thickness 

* Calculated how many low energy muons there were by using awk function to take all the entries at z = - 10 mm that are less than 500 eV 

| Thickness (mm) | Entries below 500 eV| Unique entries | 
| -------- | -------- | ----- |
| 0.9 | 115 | 41 | 
| 0.95 | 203 | 105 | 
| 1.0 | 257 | 122 |
| 1.05 | 217 | 108 |
| 1.10 | 135 | 61 |
| 1.15 | 61 | 38 |
| 1.20 | 16  | 8 | 

<img width="767" height="542" alt="image" src="https://github.com/user-attachments/assets/c2cc604c-de91-4284-b4c9-d267b2d0489b" />

