Simulations done on different degrader materials - mylar, graphite, silver and tungsten - to see how the energy distribution changed for a monochromatic beam. Simulations ran with a 3.71 MeV monochromatic beam, as this was the beam energy used in [4]. The thickness values initially used were chosen from previous simulations done for silver, mylar, and graphite and these were the largest thicknesses with efficiencies of greater than 90 %. For the following simulations first tried to match the areal densities of all four degraders. Then tried to match the energy loss to see how the energy distributions compared. 

# Degraders 

From the simulations done in the first pre-moderation page where the different degraders are sampled for different thicknesses (https://github.com/mhanes03/Simulating-low-energy/wiki/Pre%E2%80%90moderator-stage) noticed that the different degraders gave different energy spreads. To investigate this further plotted the energy distributions of mylar, graphite, silver and now tungsten for chosen thicknesses. The thicknesses chosen for mylar (0.8 mm), silver (0.1 mm) and graphite (0.5 mm) were because these were the largest thicknesses sampled because that kept the most muons above these the number of muons surviving began to drop. For tungsten chose to start with 0.05 mm because it has a large mass density of $19.2 \ g/cm^3$ which is approximately double the mass density of silver - $10.49\ g/cm^3$ - and so decided to half the thickness used for silver. 

This produced the distributions shown below, the distributions seem to similar for mylar and graphite with graphite being narrower and centred on a higher energy, and the for tungsten and silver they are also. This may because of the stopping powers for the materials at the initial energy of 3.71 MeV. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/784d56a6-a984-4553-9f0b-0c6092f9489d" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/d9a97bc7-bc84-4ace-a133-189185f95528" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/808107c4-8b80-405a-a229-43319ac1d018" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/8e99074f-a205-47af-b9c6-b549c73cce75" />


## Matching areal densities 

First attempted to match the areal densities of each of the degraders this was calculated using $dx \times \rho$ where $dx$ was the thickness of the degrader and $\rho$ was the mass density. Wanted to match the areal densities to the density used for mylar which was 0.11 $g/cm^2$ for the degraders this was already matched for graphite and silver but for tungsten a larger thickness was needed of 0.057 mm. From the distributions shown below can see that the distributions seem to be similar for the two sets of degraders again, with mylar and graphite being similar and silver and tungsten. The distribution of tungsten for this larger thickness seems to match the silver distribution more only being slightly higher mean energy value than silver. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/1d1ffe3c-5b67-44a1-81f8-151f3212a5e8" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/8543ff7f-0e4a-475a-a164-76b48874f72d" />

From these results attempted to calculate the stopping powers as shown below, using the equation $S = \frac{1}{\rho} \frac{dE}{dx}$ where $\rho$ was the mass density ($g/cm^3$), $dE$ is the energy loss (MeV) and $dx$ was the thickness (cm) of the degrader used for the simulation. The energy loss was calculated by estimating the average energy after the degrader from the distributions and subtracting from the initial energy of 3.71 MeV. 

| Degrader | Thickness ($mm$) | Energy loss ($MeV$) | Stopping power ($MeV \ cm^2/g$) | Mass density ($g/cm^3$)|
| --------------------------------------- | ------------ | ------------------------- | --------- | ----- |
| Mylar | 0.80 | 2.51 | 22.7 | 1.38 |
| Graphite | 0.50 | 2.31 | 20.4 | 2.26 |
| Silver | 0.10 | 1.11 | 10.6 | 10.49 |
| Tungsten | 0.057 | 0.96 | 8.77| 19.20 |

## Matching energy loss 

Initially thought the initial energy of the beam was 4 MeV and so the calculated values for the distributions shown below were using an initial energy of 4 MeV, and so repeated this but with the correct initial energy after. 

To see if the distributions for silver and tungsten will remain narrower if the energy loss was higher tried to calculate the thickness that would be needed to have the distributions centred about 1.4 MeV. This corresponds to an energy loss of 2.6 MeV and so silver and tungsten the corresponding thicknesses were 0.18 mm and 0.11 mm, this produced the first distribution shown below. From mentions of a 100 microns of tungsten being used in schemes described in sources such as [4] decided to see what energy distribution this produced, this is seen in the second energy distribution. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/693925d4-3efc-4c78-be1c-3a10101c15ae" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/63228696-2fdc-4c37-8872-8685ea21d3b0" />


| Degrader | Thickness ($mm$) | Areal density ($g/cm^2$) | Stopping power ($MeV \ cm^2/g$) | Mass density ($g/cm^3$)
| --------------------------------------- | ------------ | ------------------------- | --------- | ----- |
| Mylar | 0.80 | 0.11 | 25.3 | 1.38 |
| Graphite | 0.50 | 0.11 | 23.0 | 2.26 |
| Silver | 0.18 | 0.19 | 13.3| 10.49 |
| Silver | 0.16 | 0.17 | 13.3 | 10.49 |
| Tungsten | 0.11 | 0.21 | 11.7 | 19.20 |
| Tungsten | 0.1 | 0.19 | 11.7 | 19.20 |

This suggests that mylar and graphite lost more energy and had a broader energy distribution for the same areal density compared to silver and tungsten because they had approximately double the stopping power than silver and tungsten. When the energy loss was matched to the graphite and mylar shown above, and so increasing the areal density for mylar and graphite can see that the distribution lowers and broadens.

### With 3.71 MeV energy 

Using the stopping powers calculated with an initial energy of 3.71 MeV for each of the degraders then attempted to match the energy loss by setting $dE$ to 2.31 MeV hoping the average energy would close to 1.4 MeV for silver and tungsten. But as shown in the distributions below the thicknesses seem to have been too large as the distributions are mostly below 1 MeV and are much lower in amplitude than graphite and mylar, suggesting most muons were lost to the degrader. Looking at how many muons made it to z = 10 mm is shown in the table and can see that the silver and tungsten thicknesses are too large and stop the majority of the muons, this suggests the stopping power used for the calculations may be wrong. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/0ff2f402-5aec-4219-819d-8ee417945632" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/9c012089-df9a-4b32-a77c-492b1d82863d" />

| Degrader | Thickness ($mm$) | Areal density ($g/cm^2$) | Stopping power ($MeV \ cm^2/g$) | Mass density ($g/cm^3$) | Number of muons |
| --------------------------------------- | ------------ | ------------------------- | --------- | ----- | ---- |
| Mylar | 0.80 | 0.11 | 22.7 | 1.38 | 9955 |
| Graphite | 0.50 | 0.11 | 20.4 | 2.26 | 9986 |
| Silver | 0.20 | 0.21 | 10.6| 10.49 | 4172 |
| Silver | 0.208 | 0.22 | 10.6 | 10.49 | 1350 |
| Tungsten | 0.137 | 0.26 | 8.77 | 19.20 | 633 |
| Tungsten | 0.13 | 0.25 | 8.77 | 19.20 | 3110 |


## Thinner mylar and graphite 

Wanted to see if changing the areal density of the graphite and mylar so that it was half of what silver and tungsten were if this would make the distributions narrower and in the same energy range. Chose to use areal thickness of 0.11 $g/cm^2$ for silver and tungsten and then calculate the thicknesses for mylar and graphite that correspond to half the areal thickness - 0.055 $g/cm^2$. Decided to half the areal density because the stopping power of mylar and graphite for this initial energy - 3.71 MeV - was approximately double that for silver and tungsten. These are the distributions shown below, and as seen the distributions are all in the same energy range between 2.25 and 3 MeV. The energy spreads for the silver and tungsten seem to be the same, approximately 0.75 MeV, but with silver being shifted to a lower energy. The same behaviour seems to be seen for graphite and mylar with approximately 0.5 MeV spread, and silver shifted to a lower energy. This suggests that matching the areal density for materials that have similar stopping powers matches the energy spread and position. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/1921ff91-37fa-4412-821c-df6912bca3ce" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/e64b8fef-9110-49f1-934f-4391c30c5db8" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/357cae10-f232-4cd7-9e64-e77fa76a2064" />


## Making stopping power curves for each material 

