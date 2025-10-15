# Pre moderator stage 

# Degraders

To see how much energy can lose from degraders decided to vary the thickness for mylar, silver and graphite degraders and see how this impacted the mean energy of the muons that passed through. Chose to have the cell to be vacuum as shown in the diagram below so that the energy loss from just the degrader could be observed. The beam was defined as shown in the snippet below, with a mean momentum of $28 \ MeV/c$, and monochromatic so that the spread introduced by the degrader could be seen. 

<img width="559" height="271" alt="image" src="https://github.com/user-attachments/assets/c205d140-fcc3-4b26-bf3c-c8ea7d54938b" />

```
# mean momentum value chosen for Gaussian beam
param Ek=3.71 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-$cell_start sigmaX=0 sigmaY=0 meanMomentum=$P sigmaP=0.*$P nEvents=10000 particle=mu+
```

The thickness of the degraders was sampled between 0.1 and 1.5 mm in steps of 0.1 mm using the bash script shown below 

<details>

<summary>sample_val.sh</summary>

```bash
# !/bin/sh
# this bash script samples the thickness of the degrader between 0.01 mm and 1 mmm in
# steps of 0.01 mm

for thickness in $(seq 0.1 0.1 1.5)
do 
    # makes directory for thickness
    mkdir $thickness

    # coping the input file into the directory corresponds to thickness being run
    cp -r ./input.g4bl ./$thickness

    # moves into the directory for thickness being sampled
    cd $thickness

    # prints the current working directory
    pwd 

    # prints which thickness the simulation is being run with 
    echo "Running simulation for thickness = "$thickness 'mm'

    # runs simulation in the correct thickness directory
    apptainer run --app g4blmpi ~/g4blmpi_muoncooling_20250821.sif 16 input.g4bl degrader_thickness=$thickness > g4_out.txt

    mkdir zntuples
    mv Z* ./zntuples

    # move to previous directory
    cd ..

done 

```



</details>


The plots shown below demonstrate the percent of energy lost from the initial energy - 3.71 MeV - and the percent of muons that made it through the degrader just after the degrader at Z = 10 mm. The degrader was placed at 9 mm and the cell begins at 10 mm and so this would be number of muons and their energy just as they enter the cell. From below can see that for mylar the number of muons making it through the degrader remains constant until the thickness was increased above 0.8 mm, for graphite this happened at above 0.5 mm and silver was above 0.1 mm. For each of the degraders the percent of muons decreases rapidly to zero after. Comparing these thickness regions to the energy plot can see that above these thicknesses the energy of muons making it through drops below 10 % of the original energy so approximately 1 MeV. 

<img width="823" height="302" alt="image" src="https://github.com/user-attachments/assets/0987ca5d-4d2c-48c0-b587-bd7580c3eeda" />


## Mylar

<img width="804" height="295" alt="image" src="https://github.com/user-attachments/assets/27cd6a51-d2c3-4a5c-90e7-87d43164da84" />

### Thickness = 0.8 mm

![energy_v_time_log](https://github.com/user-attachments/assets/b58190c5-fe8e-4f11-8eee-15108868e116)


### Thickness = 0.9 mm

![energy_v_time_log](https://github.com/user-attachments/assets/f98e45db-ee01-442b-884c-f1f63bf03613)


### Thickness = 1.0 mm  

![energy_v_time_log](https://github.com/user-attachments/assets/6b3030cf-3606-4a14-a3ba-2a450216cf03)


## Graphite

<img width="824" height="303" alt="image" src="https://github.com/user-attachments/assets/9ad84c23-adcc-4820-a0bd-771994e57978" />

### Thickness = 0.5 mm

![energy_v_time_log](https://github.com/user-attachments/assets/bb55c35e-1bb1-4930-9d0c-83d942330e2c)

### Thickness = 0.6 mm

![energy_v_time_log](https://github.com/user-attachments/assets/bddeaa8b-c3bc-4cb9-9248-c83a62fa60e9)

### Thickness = 0.7 mm

![energy_v_time_log](https://github.com/user-attachments/assets/977428a2-d1ff-4d1f-93e6-b5369086b61f)


## Silver 

<img width="832" height="303" alt="image" src="https://github.com/user-attachments/assets/9df05a7f-d189-4606-8ac8-725413e4c4d8" />

### Thickness = 0.1 mm

![energy_v_time_log](https://github.com/user-attachments/assets/3a1313e9-3095-4e67-90a3-d0c8cb0b70d7)

### Thickness = 0.2 mm

![energy_v_time_log](https://github.com/user-attachments/assets/fd27f63b-14bb-470f-a9b4-496c2d34cbbe)


### Thickness = 0.3 mm

![energy_v_time_log](https://github.com/user-attachments/assets/d7e50357-179b-4353-812d-50aba759ad7e)


# Electric field 

To slow the initial muon beam to the correct energy regime so that frictional cooling can take place which is below 50 keV will try using a constant electric field that acts in the negative z direction. First ran the simulations with just the electric field acting on the muon beam to see how much energy would be lost to the electric field alone. Then added the helium into the cell, at first with the same density that gave the best results in the frictional cooling section - $8.30 \ \times 10^{-7} \ g/cm^{3}$ to see how this affected the energy loss of the muons. 

## No degrader or helium 

Aim was to get the muons to be at an average energy of approximately 10 keV from initial 4 MeV using only the electric field to slow them down, decided to do it in 500 mm. And so first applied an electric field strength of -3.99 MV/m and then -7.98 MV/m 

<img width="490" height="216" alt="image" src="https://github.com/user-attachments/assets/8715f70d-181f-4872-82c4-1cf077544371" />

### E = -3.99 MV/m 

<img width="734" height="503" alt="image" src="https://github.com/user-attachments/assets/aebfa184-3044-413b-92da-67717149c62e" />


### E = -7.98 MV/m

<img width="716" height="474" alt="image" src="https://github.com/user-attachments/assets/3c272421-3271-4d57-9f0f-a8e4c822d1ba" />

Though this gets the muons to a correct energy scheme the muons seem to turn around and gain the energy back and exit the front of the cell as shown by the plot shown below, where the number of muons remains constant at 20 000. This suggests they have turned around because this is double the number of muons put into the simulation. 

<img width="628" height="436" alt="image" src="https://github.com/user-attachments/assets/edb8a1b8-72d7-434c-99b4-0989a8531489" />

## Lower electric fields

Chose to see the energy loss for lower electric fields and so sampled between 1 MV/m and 3 MV/m in steps of 0.5 MV/m using the bash script shown below 

<details>

<summary>change_elec_field.sh</summary>


```bash
# !/bin/sh


for electric in $(seq 1 0.5 3)
do 

   mkdir $electric 
   cd $electric

   cp ../input.g4bl . 

   # prints which thickness the simulation is being run with 
   echo "Running simulation for an E-field =" $electric 'kV/m'

   pwd 

   apptainer run --app g4blmpi ~/g4blmpi_muoncooling_20250821.sif 16 input.g4bl E_field_magnitude=$electric > g4_out.txt

   mkdir zntuples
   mv Z* zntuples

   cd ..

done 


```



</details>

For each of the electric fields shown below the energy loss expected was seen and the number of muons for each of them remained at 10 000 at all z positions, suggesting that none turned around. This may be because the beam was monochromatic so there would be less low energy muons and so less likely to have muons being turned around by the field. Will simulate 1 MV/m as this is the most achievable field for the cell and up to 3 MV/m to see how a larger field will impact the slowing of the muons. 

## E = -1.0 MV/m 

<img width="576" height="407" alt="image" src="https://github.com/user-attachments/assets/9bddccec-df1d-41ef-b997-85b2cab7cf2d" />


## E = -1.5 MV/m

<img width="591" height="412" alt="image" src="https://github.com/user-attachments/assets/f37b9673-d016-49bb-986d-3f710767102b" />

## E = -2.0 MV/m


<img width="551" height="375" alt="image" src="https://github.com/user-attachments/assets/63079018-ff85-4ac7-9261-c243fffc27e5" />


## E = -2.5 MV/m 

<img width="597" height="411" alt="image" src="https://github.com/user-attachments/assets/09ad5cb6-5659-41b9-9dd0-a96d1f402489" />


## E = -3.0 MV/m 

<img width="483" height="350" alt="image" src="https://github.com/user-attachments/assets/d94baa9e-ea05-44b0-b856-b63d1b7b1094" />


## Helium 

<img width="480" height="198" alt="image" src="https://github.com/user-attachments/assets/2f436aca-49d0-4b74-b81b-0387141c4b84" />


For both of the fields sampled below the number of muons remained at 10 000 and so suggests that the fields are not too strong that they slow the muons too much that they turn around at the moment. Comparing the plots shown below to without the helium above the energy reached by the end of the cell is the same this suggests that the muons are at too high of an energy to interact with this density of helium, as the density is very low at ~ 8 $\times \ 10^{-7} \ g/cm^{3}$. This will be because the muons are still in the part of the stopping curve where the stopping power decreases as the kinetic energy increases, and so the stopping power will be low especially in comparison to the electric field which is impacting their average energy more. This suggests may need a higher density of helium in this section of the cell so that the helium has an impact. 

## E = -3.0 MV/m 

<img width="561" height="393" alt="image" src="https://github.com/user-attachments/assets/439cc5e4-f16d-47b4-82cd-ef30e6fe999c" />


## E = -1.0 MV/m 

<img width="561" height="400" alt="image" src="https://github.com/user-attachments/assets/046f532e-263c-4bf1-8166-2c95ff5ad090" />



## Degrader and vacuum 

<img width="479" height="217" alt="image" src="https://github.com/user-attachments/assets/09de6918-830d-4aea-ad33-e485064a96df" />

From the plots shown below the degrader has lowered the initial average energy to approximately 1.7 MeV and so the electric fields are able to lower the average energy to a lower energy. This does mean that for E = -3.0 MV/m that some of the muons are beginning to turn around as their energy is lower but there are still approximately 9000 at 500 mm. 

## E = -3.0 MV/m 

<img width="568" height="403" alt="image" src="https://github.com/user-attachments/assets/60d1965a-32e7-4b1e-9c22-a24b74c4c8d0" />

<img width="588" height="406" alt="image" src="https://github.com/user-attachments/assets/d700a020-47d3-4766-aace-1a535967aebb" />


## E = -1.0 MV/m 

<img width="586" height="412" alt="image" src="https://github.com/user-attachments/assets/0c6ba3fa-4091-49a6-bc8c-266d77fe23a7" />

<img width="578" height="407" alt="image" src="https://github.com/user-attachments/assets/faece90a-cede-4cd8-95bc-4b40b0fe9792" />


## Helium and degrader 

<img width="487" height="240" alt="image" src="https://github.com/user-attachments/assets/88f00d29-6755-4f9c-b5ea-004f2961a859" />
 
When the helium was added as shown in the diagram above the average energy reached by the end of the cell seemed to be unaffected, this suggests that the density is too low for this energy range and so will not have an appreciable impact on the energy loss of the muons. 

## Run one 

* Pressure = 5 mbar
* Temperature = 290 K
* Input energy = 4 MeV 
* Degrader = Mylar, 0.8 mm

## E = -3.0 MV/m 

<img width="566" height="403" alt="image" src="https://github.com/user-attachments/assets/987409b4-39dd-43af-8d57-c794eb6cf880" />

<img width="591" height="407" alt="image" src="https://github.com/user-attachments/assets/7c71bd97-641c-46ed-8265-44cbed20b107" />

## E = -1.0 MV/m

<img width="586" height="402" alt="image" src="https://github.com/user-attachments/assets/1f02ccab-9fd1-473e-808c-4b1537fd4364" />

<img width="587" height="408" alt="image" src="https://github.com/user-attachments/assets/8ace1740-1606-4afa-918a-e8b6b9a3b068" />

## Run two 

* Pressure = 50 mbar
* Temperature = 10 K
* Input energy = 4 MeV 
* Degrader = Mylar, 0.8 mm


## Forward and backward electric field 

<img width="748" height="282" alt="image" src="https://github.com/user-attachments/assets/4d432c48-448d-4552-b9c2-8fa9f377c419" />

## E = -3.0 MV/m and E = 24 kV/m

<img width="551" height="412" alt="image" src="https://github.com/user-attachments/assets/f6e99537-509b-427e-8601-a5325f5e15f6" />

<img width="613" height="406" alt="image" src="https://github.com/user-attachments/assets/b75c087b-ec54-41c3-9658-ac99ae188f32" />


## E = -1.0 MV/m and E = 24 kV/m

<img width="446" height="332" alt="image" src="https://github.com/user-attachments/assets/70ad2ed9-d40f-464c-bfce-8fc046380c9d" />

<img width="516" height="333" alt="image" src="https://github.com/user-attachments/assets/2179057c-c374-4cfa-a566-86cd78fbf124" />


## With two degraders

<img width="796" height="277" alt="image" src="https://github.com/user-attachments/assets/4cbaa2e3-0f1f-4c15-9c81-e016dcce28c0" />






