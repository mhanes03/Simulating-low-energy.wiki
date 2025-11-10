# Pre-moderator stage 

The aim of this section of the cooling cell is to prepare the beam for the frictional cooling section, this is because for the frictional cooling scheme to work the muons need to have kinetic energy in the region of the stopping power curve where the stopping power in helium increases as kinetic energy increases. For muons in helium this energy range is below 50 keV, this means the muon beam needs to be cooled from approximately 4 MeV to approximately 50 keV [2-10].

# Degraders

To see how much energy the muons can lose from degraders decided to vary the thickness for mylar, silver and graphite degraders and see how this impacted the mean energy of the muons that passed through. Chose to have the cell to be vacuum as shown in the diagram below so that the energy loss from just the degrader could be observed. The beam was defined as shown in the snippet below, with a mean momentum of $28 \ MeV/c$, and monochromatic so that the spread introduced by the degrader could be seen. 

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
# this bash script samples the thickness of the degrader between 0.1 mm and 1.5 mmm in
# steps of 0.1 mm

for thickness in $(seq 0.1 0.1 1.5)
do 
    # makes directory for thickness
    mkdir $thickness

    # copying the input file into the directory that corresponds to thickness being run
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


The plots shown below demonstrate the percent of energy lost from the initial energy - 3.71 MeV - and the percent of muons that made it through the degrader just after the degrader at Z = 10 mm. The degrader was placed at 9 mm and the cell begins at 10 mm and so this would be number of muons and their energy just as they enter the cell. From below can see that for mylar the number of muons making it through the degrader remains constant until the thickness was increased above 0.8 mm, for graphite this happened at above 0.5 mm and silver was above 0.1 mm. For each of the degraders the percent of muons decreases rapidly to zero after. Comparing these thickness regions to the energy plot can see that above these thicknesses the energy of muons making it through drops below 10 % of the original energy so approximately 1 MeV. This suggests that a mylar thickness between 0.8 and 0.9 mm would be the most suitable because it keeps almost all the muons but decreases the beam energy to approximately 30 % of the original value, this is a larger than silver (~70 % for 0.1 mm thickness) and graphite (~35 % for 0.5 mm thickness) can provide while keeping the same number of muons. 

<img width="823" height="302" alt="image" src="https://github.com/user-attachments/assets/0987ca5d-4d2c-48c0-b587-bd7580c3eeda" />

Below shows the plots of how much energy and the number of muons for each of the degraders individually. Along with the energy versus time gif for each degrader for last thickness value mostly all muons are kept, and then the two following the drop. 

## Mylar

<details>

<summary>input.g4bl</summary>


```
physics muCool list=0 disable=Decay

trackcuts keep=mu+ maxTime=1e+9 steppingVerbose=1

param epsMax=1e-3

**********************************Parameters******************************************

************************************Gas cell*******************************************
* cell dimensions in mm defined

# how far from the start of the world the gas cell will begin
param cell_start=10.0

# length and radius dimensions
param -unset cell_length=1000.0
param -unset cell_radius=40.0

*****************************Fields*************************************************

# magnetic fields
param sol_inner_R=$cell_radius+0.1 
param sol_outer_R=$sol_inner_R+2

****************************Placing the gas cell*************************************

# creating the gas cell and placing the cell
tubs cell outerRadius=$cell_radius length=$cell_length material=Vacuum color=0,1,0
place cell z=$cell_start+($cell_length/2)  

*******************************Degrader parameters**************************************
* degrader thickness in mm

# in mm
param -unset degrader_thickness=0.88

# in K
param degrader_temp=298

# defining the degrader and placing the degrader
tubs degrader outerRadius=$cell_radius length=$degrader_thickness material=MYLAR color=1,0,0 
place degrader z=0.9*$cell_start

*****************************Fields****************************************************

*****************************Magnetic field********************************************

# defines the solenoidal field parameters, small offset used so that particle trakcs that 
# die on the solenoid are not included in the beamlossntuple


coil default material=Cu 

solenoid default alternate=1 color=0,1,0 kill=1

coil Focus1 innerRadius=$sol_inner_R outerRadius=$sol_outer_R length=$cell_length*2

# need a coil and current, coil defined above as Focus1
solenoid USFocus coilName=Focus1 current=1990 

# field lines shown in visualisation
fieldlines exit=1 center=0,0,$cell_start nLines=100

# adds the solenoid to the world
place USFocus z=($cell_length/2)+$cell_start

********************************Setting up the beam************************************

# mean momentum value chosen for Gaussian beam
param Ek=3.71 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-$cell_start sigmaX=0 sigmaY=0 meanMomentum=$P sigmaP=0.*$P nEvents=10000 particle=mu+

************************Setting up the tuples*****************************************

fieldntuple field file=field z=-10,1010,10 format=ascii

**************************zntuple*****************************************************

zntuple zloop=-$cell_start:($cell_start+$cell_length):10 format=asciiExtended

***********************beamlossntuple trace profile***********************************

beamlossntuple beamloss filename=beamloss require=(z>$cell_start&&z<$cell_start+$cell_length&&(Pz*Pz+Py*Py+Px*Px)<0.001&&PDGid==-13&&(x*x+y*y<$cell_radius*$cell_radius)) format=asciiExtended

profile filename=profile.txt particle=mu+ zloop=-$cell_start:($cell_start+$cell_length):10 coordinates=centerline

*****************************timentuples***********************************************

do tim 0 2500
  timentuple time_output file=time_output time=$tim format=asciiExtended referenceParticle=1
enddo 

```


</details>

<img width="804" height="295" alt="image" src="https://github.com/user-attachments/assets/27cd6a51-d2c3-4a5c-90e7-87d43164da84" />

The distributions shown below are for the thicknesses 0.7, 0.8 and 0.9 mm to show that as the thickness was increased the distribution energy spread increased and moved further left. The lowest energy spread was for 0.7 mm, between 1 MeV and 2 MeV centred on 1.6 MeV and so in the interest of keeping a narrower energy spread 0.7 mm may be better than 0.8 mm because they have the same efficiency. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/c97aec5a-f31e-463c-8576-8f41e9b3a0b7" />

Below are the energy versus time gifs as a function of z for thicknesses 0.8, 0.9, and 1.0 mm to demonstrate that when a degrader was used an energy spread was introduced into the system. The largest spread was for a thickness of 0.9 mm between just above 1 MeV to 10 keV with the smallest spread being for 1.0 mm due to less muons making it through the degrader (less than 10 %). This suggests that the thickness should not be increased above 0.9 mm for this energy as the muons struggle to make it through. For a thickness of 0.8 mm the spread was between 0.1 MeV and 1.75 MeV. In the interest of keeping as many muons as possible 0.8 mm is the best out of these three thicknesses, because only half make it through for 0.9 mm and less than 10 % for 1 mm, and it lowers the energy to an average value of 1.2 MeV. 

### Thickness = 0.8 mm

![energy_v_time_log](https://github.com/user-attachments/assets/b58190c5-fe8e-4f11-8eee-15108868e116)


### Thickness = 0.9 mm

![energy_v_time_log](https://github.com/user-attachments/assets/f98e45db-ee01-442b-884c-f1f63bf03613)


### Thickness = 1.0 mm  

![energy_v_time_log](https://github.com/user-attachments/assets/6b3030cf-3606-4a14-a3ba-2a450216cf03)


## Graphite

<details>

<summary>input.g4bl</summary>

```
physics muCool list=0 disable=Decay

trackcuts keep=mu+ maxTime=1e+9 steppingVerbose=1

param epsMax=1e-3

**********************************Parameters******************************************

************************************Gas cell*******************************************
* cell dimensions in mm defined

# how far from the start of the world the gas cell will begin
param cell_start=10.0

# length and radius dimensions
param -unset cell_length=1000.0
param -unset cell_radius=40.0

*****************************Fields*************************************************

# magnetic fields
param sol_inner_R=$cell_radius+0.1 
param sol_outer_R=$sol_inner_R+2

****************************Placing the gas cell*************************************

# creating the gas cell and placing the cell
tubs cell outerRadius=$cell_radius length=$cell_length material=Vacuum color=0,1,0
place cell z=$cell_start+($cell_length/2)  

*******************************Degrader parameters**************************************
* degrader thickness in mm

# in mm
param -unset degrader_thickness=0.88

# in K
param degrader_temp=298

# defining the degrader and placing the degrader
tubs degrader outerRadius=$cell_radius length=$degrader_thickness material=GRAPHITE color=1,0,0 
place degrader z=0.9*$cell_start

*****************************Fields****************************************************

*****************************Magnetic field********************************************

# defines the solenoidal field parameters, small offset used so that particle trakcs that 
# die on the solenoid are not included in the beamlossntuple


coil default material=Cu 

solenoid default alternate=1 color=0,1,0 kill=1

coil Focus1 innerRadius=$sol_inner_R outerRadius=$sol_outer_R length=$cell_length*2

# need a coil and current, coil defined above as Focus1
solenoid USFocus coilName=Focus1 current=1990 

# field lines shown in visualisation
fieldlines exit=1 center=0,0,$cell_start nLines=100

# adds the solenoid to the world
place USFocus z=($cell_length/2)+$cell_start

********************************Setting up the beam************************************

# mean momentum value chosen for Gaussian beam
param Ek=3.71 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-$cell_start sigmaX=0 sigmaY=0 meanMomentum=$P sigmaP=0.*$P nEvents=10000 particle=mu+

************************Setting up the tuples*****************************************

fieldntuple field file=field z=-10,1010,10 format=ascii

**************************zntuple*****************************************************

zntuple zloop=-$cell_start:($cell_start+$cell_length):10 format=asciiExtended

***********************beamlossntuple trace profile***********************************

beamlossntuple beamloss filename=beamloss require=(z>$cell_start&&z<$cell_start+$cell_length&&(Pz*Pz+Py*Py+Px*Px)<0.001&&PDGid==-13&&(x*x+y*y<$cell_radius*$cell_radius)) format=asciiExtended

profile filename=profile.txt particle=mu+ zloop=-$cell_start:($cell_start+$cell_length):10 coordinates=centerline

*****************************timentuples***********************************************

do tim 0 2500
  timentuple time_output file=time_output time=$tim format=asciiExtended referenceParticle=1
enddo 

```


</details>

<img width="824" height="303" alt="image" src="https://github.com/user-attachments/assets/9ad84c23-adcc-4820-a0bd-771994e57978" />

Below are the distributions for between 0.4 mm and 0.6 mm to show how the energy spread changes as the thickness of the degrader was increased. The narrowest energy distribution being for 0.4 mm between 1.4 MeV and 2.4 MeV, compared to 0.5 mm which was 0.6 MeV up to 1.9 MeV. Though 0.4 mm gave a narrower spread it may not be the most suitable because the average energy is still quite high at 2 MeV, and the energy spread is not significantly lower. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/6096e66c-6e11-4273-a9fc-8e8a9e82d920" />

Below shows the energy versus time gifs as a function of z for graphite degrader thicknesses between 0.5 mm and 0.7 mm. Compared to the mylar the energy spread for 0.5 mm is much narrower with most muons between 2 MeV and 0.6 MeV. Then compared to a higher thickness of graphite the energy spread is very large for 0.6 mm between 1 MeV and 10 keV, for 0.7 mm very few muons make it through and are at very low energies. If picking graphite 0.5 mm seems like the most suitable because it is able to decrease the average energy of the beam to 35 % of its original energy and has a narrower energy spread than 0.6 mm of graphite and 0.8 mm of mylar. 


### Thickness = 0.5 mm

![energy_v_time_log](https://github.com/user-attachments/assets/bb55c35e-1bb1-4930-9d0c-83d942330e2c)

### Thickness = 0.6 mm

![energy_v_time_log](https://github.com/user-attachments/assets/bddeaa8b-c3bc-4cb9-9248-c83a62fa60e9)

### Thickness = 0.7 mm

![energy_v_time_log](https://github.com/user-attachments/assets/977428a2-d1ff-4d1f-93e6-b5369086b61f)


## Silver 

<details>

<summary>input.g4bl</summary>

```
physics muCool list=0 disable=Decay

trackcuts keep=mu+ maxTime=1e+9 steppingVerbose=1

param epsMax=1e-3

**********************************Parameters******************************************

************************************Gas cell*******************************************
* cell dimensions in mm defined

# how far from the start of the world the gas cell will begin
param cell_start=10.0

# length and radius dimensions
param -unset cell_length=1000.0
param -unset cell_radius=40.0

*****************************Fields*************************************************

# magnetic fields
param sol_inner_R=$cell_radius+0.1 
param sol_outer_R=$sol_inner_R+2

****************************Placing the gas cell*************************************

# creating the gas cell and placing the cell
tubs cell outerRadius=$cell_radius length=$cell_length material=Vacuum color=0,1,0
place cell z=$cell_start+($cell_length/2)  

*******************************Degrader parameters**************************************
* degrader thickness in mm

# in mm
param -unset degrader_thickness=0.88

# in K
param degrader_temp=298

# defining the degrader and placing the degrader
tubs degrader outerRadius=$cell_radius length=$degrader_thickness material=Ag color=1,0,0 
place degrader z=0.9*$cell_start

*****************************Fields****************************************************

*****************************Magnetic field********************************************

# defines the solenoidal field parameters, small offset used so that particle trakcs that 
# die on the solenoid are not included in the beamlossntuple


coil default material=Cu 

solenoid default alternate=1 color=0,1,0 kill=1

coil Focus1 innerRadius=$sol_inner_R outerRadius=$sol_outer_R length=$cell_length*2

# need a coil and current, coil defined above as Focus1
solenoid USFocus coilName=Focus1 current=1990 

# field lines shown in visualisation
fieldlines exit=1 center=0,0,$cell_start nLines=100

# adds the solenoid to the world
place USFocus z=($cell_length/2)+$cell_start

********************************Setting up the beam************************************

# mean momentum value chosen for Gaussian beam
param Ek=3.71 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-$cell_start sigmaX=0 sigmaY=0 meanMomentum=$P sigmaP=0.*$P nEvents=10000 particle=mu+

************************Setting up the tuples*****************************************

fieldntuple field file=field z=-10,1010,10 format=ascii

**************************zntuple*****************************************************

zntuple zloop=-$cell_start:($cell_start+$cell_length):10 format=asciiExtended

***********************beamlossntuple trace profile***********************************

beamlossntuple beamloss filename=beamloss require=(z>$cell_start&&z<$cell_start+$cell_length&&(Pz*Pz+Py*Py+Px*Px)<0.001&&PDGid==-13&&(x*x+y*y<$cell_radius*$cell_radius)) format=asciiExtended

profile filename=profile.txt particle=mu+ zloop=-$cell_start:($cell_start+$cell_length):10 coordinates=centerline

*****************************timentuples***********************************************

do tim 0 2500
  timentuple time_output file=time_output time=$tim format=asciiExtended referenceParticle=1
enddo 
```


</details>
<img width="832" height="303" alt="image" src="https://github.com/user-attachments/assets/9df05a7f-d189-4606-8ac8-725413e4c4d8" />

The distributions shown below demonstrate the dramatic increase in energy spread as the thickness was increased from 0.1 mm to 0.2 mm, not only does the energy spread increase but the amplitude of the distribution decreases drastically for 0.2 mm thickness. This suggests that above 0.1 mm of silver is too thick for this energy, and so out of the thicknesses sampled for silver 0.1 mm was the best one but it doesn't decrease the average energy much (reduced to approximately 2.6 MeV). 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/5a0151ee-566a-433d-a69a-d870fa0cad4f" />

The energy versus time gifs as a function of z are shown below for thicknesses 0.1, 0.2 and 0.3 mm for silver. From these can see than 0.1 mm has a narrow energy spread between 3 MeV and 1 MeV with a few below this, but as the thickness increases the energy spread increases along with the time spread dramatically for 0.2 mm thickness, with no muons surviving past the degrader. None of the thicknesses sampled for silver seem to suitable because 0.1 mm though it has a narrow energy and time spread it does not lower the energy of the muons enough. Whereas 0.2 mm does lower the energy of the muons more the energy spread and time spread is very large, with only 40 % of the original muons surviving the degrader, and 0.3 mm is way too thick as none of the muons are able to get through. 


### Thickness = 0.1 mm

![energy_v_time_log](https://github.com/user-attachments/assets/3a1313e9-3095-4e67-90a3-d0c8cb0b70d7)

### Thickness = 0.2 mm

![energy_v_time_log](https://github.com/user-attachments/assets/fd27f63b-14bb-470f-a9b4-496c2d34cbbe)


### Thickness = 0.3 mm

![energy_v_time_log](https://github.com/user-attachments/assets/d7e50357-179b-4353-812d-50aba759ad7e)


# Electric field 

To slow the initial muon beam to the correct energy regime so that frictional cooling can take place which is below 50 keV will try using a constant electric field that acts in the negative z direction. First ran the simulations with just the electric field acting on the muon beam to see how much energy would be lost to the electric field alone. Then added the helium into the cell, at first with the same density that gave the best results in the frictional cooling section - $8.30 \ \times 10^{-7} \ g/cm^{3}$ to see how this affected the energy loss of the muons. 

## No degrader or helium 

Aim was to get the muons to be at an average energy of approximately 10 keV from initial 4 MeV using only the electric field to slow them down, decided to do it in 500 mm, because planned for the frictional section to be approximately 500 mm and the whole cell to be a metre. And so first applied an electric field strength of -3.99 MV/m, which would have been enough to do it in a metre, and then -7.98 MV/m which should do it over the 500 mm. The average energy versus z position along the cell are shown below, for both the plots the average energy is as expected. 

<img width="490" height="216" alt="image" src="https://github.com/user-attachments/assets/8715f70d-181f-4872-82c4-1cf077544371" />

### E = -3.99 MV/m 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/aebfa184-3044-413b-92da-67717149c62e" />


### E = -7.98 MV/m

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/3c272421-3271-4d57-9f0f-a8e4c822d1ba" />

Though this gets the muons to a correct energy scheme the muons seem to turn around and gain the energy back and exit the front of the cell as shown by the plot shown below, where the number of muons remains constant at 20 000. This suggests they have turned around because this is double the number of muons put into the simulation. This suggests that this large of a field would not be suitable for the pre-moderator section because the muons would not make it to the frictional section, and even though they lost the energy they gain it back after turning around. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/edb8a1b8-72d7-434c-99b4-0989a8531489" />

## Lower electric fields

Chose to see the energy loss for lower electric fields and so sampled between 1 MV/m and 3 MV/m in steps of 0.5 MV/m using the bash script shown below, as the fields used before were too high. 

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

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/9bddccec-df1d-41ef-b997-85b2cab7cf2d" />


## E = -1.5 MV/m

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/f37b9673-d016-49bb-986d-3f710767102b" />

## E = -2.0 MV/m


<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/63079018-ff85-4ac7-9261-c243fffc27e5" />


## E = -2.5 MV/m 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/09ad5cb6-5659-41b9-9dd0-a96d1f402489" />


## E = -3.0 MV/m 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/d94baa9e-ea05-44b0-b856-b63d1b7b1094" />


## Helium 

<img width="480" height="198" alt="image" src="https://github.com/user-attachments/assets/2f436aca-49d0-4b74-b81b-0387141c4b84" />


For both of the fields sampled below the number of muons remained at 10 000 and so suggests that the fields are not too strong that they slow the muons too much that they turn around at the moment. Comparing the plots shown below to without the helium above the energy reached by the end of the cell is the same this suggests that the muons are at too high of an energy to interact with this density of helium, as the density is very low at ~ 8 $\times \ 10^{-7} \ g/cm^{3}$. This will be because the muons are still in the part of the stopping curve where the stopping power decreases as the kinetic energy increases, and so the stopping power will be low especially in comparison to the electric field which is impacting their average energy more. This suggests may need a higher density of helium in this section of the cell so that the helium has an impact. 

## E = -3.0 MV/m 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/439cc5e4-f16d-47b4-82cd-ef30e6fe999c" />


## E = -1.0 MV/m 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/046f532e-263c-4bf1-8166-2c95ff5ad090" />



## Degrader and vacuum 

<img width="479" height="217" alt="image" src="https://github.com/user-attachments/assets/09de6918-830d-4aea-ad33-e485064a96df" />

From the plots shown below the degrader has lowered the initial average energy to approximately 1.7 MeV and so the electric fields are able to lower the average energy to a lower energy. This does mean that for E = -3.0 MV/m that some of the muons are beginning to turn around as their energy is lower but there are still approximately 9000 at 500 mm. However, it suggests that only approximately 1000 muons have turned around, and so still has a 90 % efficiency. 

## E = -3.0 MV/m 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/60d1965a-32e7-4b1e-9c22-a24b74c4c8d0" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/d700a020-47d3-4766-aace-1a535967aebb" />


## E = -1.0 MV/m 

For the lower field though the number of muons remains relatively constant only with some lost to the degrader, this will be because unlike -3 MV/m the energy is not lowered enough. The expected amount of energy was lost, 0.5 MeV, as shown in the average energy versus z plot below. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/0c6ba3fa-4091-49a6-bc8c-266d77fe23a7" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/faece90a-cede-4cd8-95bc-4b40b0fe9792" />


## Helium and degrader 

<img width="487" height="240" alt="image" src="https://github.com/user-attachments/assets/88f00d29-6755-4f9c-b5ea-004f2961a859" />
 
This run involved adding helium to the degrader and electric field simulated above, but as shown in the average energy versus z position the average energy has not changed. This suggests that the density may be too low to have an impact of the majority of muons, instead only affecting the low energy muons, and so not changing the average much. 

## Run one 

* Pressure = 5 mbar
* Temperature = 290 K
* Input energy = 4 MeV 
* Degrader = Mylar, 0.8 mm

From the plots below for both -3 MV/m and -1 MV/m can see that the helium added hasn't had an impact on the average as these are showing the same results as the vacuum above. This suggests that the helium is too low a density to lose energy. 

## E = -3.0 MV/m 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/987409b4-39dd-43af-8d57-c794eb6cf880" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/7c71bd97-641c-46ed-8265-44cbed20b107" />

## E = -1.0 MV/m

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/1f02ccab-9fd1-473e-808c-4b1537fd4364" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/8ace1740-1606-4afa-918a-e8b6b9a3b068" />

## Run two 

This run involved adding a forward field to the second half of the cell, with helium throughout, as this is needed for the frictional cooling section with the forward field. This was to see how effective the two cells would be with just a degrader at the start and a negative electric field. To assess this 

* Pressure = 5 mbar
* Temperature = 290 K
* Input energy = 4 MeV 
* Degrader = Mylar, 0.8 mm

## Forward and backward electric field 

Have now added a forward field as shown in the diagram below as this will be the frictional cooling part of the cell, this is too see if just using the electric field if can get muons into the frictional regime. 

<img width="748" height="282" alt="image" src="https://github.com/user-attachments/assets/4d432c48-448d-4552-b9c2-8fa9f377c419" />

Below shows the diagram above implemented but for two different magnitudes of backwards field, -3 and -1 MV/m this is to see if can achieve any success using a lower electric field as -3 MV/m is not feasible. From the average energy plots it does not look as though the majority of muons have reached the equilibrium energy. But this is to be expected because the average before they enter the frictional regime at 500 mm is not less than 50 keV. 

## E = -3.0 MV/m and E = 24 kV/m

After sorting the entries of the zntuples using the bash script below, was able to see how many muons had made it to each energy range. The data in the table was taken from the 1010 mm zntuple as this was the end of the frictional cooling section of the cell and from this can see that 105 muons were able to make it an energy less than 1 keV, with over three times the number of muons being less than 50 keV and so could have been able to reach equilibrium. 

<details>

<summary>sort_by_energy.sh</summary>


```bash


```


</details>

| Thickness of first degrader (microns) | Energy range | Number of entries in file |
| --------------------------------------- | ------------ | ------------------------- |
| 0.8 | E < 1 keV | 105 |
|0.8 | E < 50 keV | 355 |
| 0.8 | E > 50 keV | 8062 |


<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/f6e99537-509b-427e-8601-a5325f5e15f6" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/b75c087b-ec54-41c3-9658-ac99ae188f32" />

The gifs below demonstrate how some muons are able to reach the equilibrium energy which is approximately 0.9 MeV, shown by the clump of muons that form after 510 mm below 1 keV. 

![energy_v_time_log](https://github.com/user-attachments/assets/2acf578a-7cca-49fa-9c26-6ba3c6547803)

This gif below was used to see how many muons are going in the opposite direction and where in the cell this happens the most, and as shown below it is within the large negative e-field that muons start to turn around. However, once in the frictional cooling section of the cell there are very few muons moving backwards. 

![energy_v_time_log_coded](https://github.com/user-attachments/assets/f6052c71-5c88-4de5-a67e-2c7a6706cec6)

### Impact of the E-fields

The distributions below show first the impact of the -3 MV/m field over the first half the cell, showing how the electric field shifts the distribution to a lower average energy and decreases the energy spread that was introduced by the initial degrader. As the spread after the degrader at z = 10 mm was just over 1 MeV but decreases a little bit to just below 0.75 MeV. The next distribution across shows the impact of the frictional cooling, so the positive field 24 kV/m, from this can see that the distribution doesn't change much except there is a slight shift to a lower average and the bars below 0.1 MeV seem to have increased in amplitude slightly. The last two distributions first show all the muons with less than or equal to 1 keV of energy at 520 mm (start of frictional cooling cell) and 1010 mm (end of frictional cooling cell), the change in these distributions highlights the increase in the number of muons within this energy range, most being between 0.4 MeV and 0.9 MeV. The last distribution shows all the muons with less than or equal to 50 keV which is the energy below which the muons could reach equilibrium energy, it is clear that as the cell continues more are able to fall down to a lower energy shown by the spike below 5 keV. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/068720d7-f8d8-40b9-8155-c49cf5ad9c05" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/bea6806d-5a57-4fd1-a9f0-2cd5591f4f5f" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/d04aa463-98dd-48f9-9985-f1fa4e7a71eb" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/4739d261-39cd-4dea-9f97-bd2453adedbc" />


## E = -1.0 MV/m and E = 24 kV/m

From the average plots can see that the average energy was not lowered as much as -3 MV/m as expected, though from the number of muons plot it is suggested that less muons didn't turn around.

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/70ad2ed9-d40f-464c-bfce-8fc046380c9d" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/2179057c-c374-4cfa-a566-86cd78fbf124" />

The gifs below demonstrate that no muons were able to lose enough energy to enter the frictional cooling regime, as they were not low enough in energy instead they just went through the cell unaffected. 

![energy_v_time_log](https://github.com/user-attachments/assets/d7433c5e-0bb6-41d5-888c-1cf24987c573)

![energy_v_time_log_coded](https://github.com/user-attachments/assets/37f0a091-fbf8-4a01-9176-25460e6b1af6)

### Impact of electric fields

The distributions shown below further illustrate that the first section of the whole cell had an impact shifting the distribution to a lower average value but the frictional cooling section had no impact on the muons and they went through the cell mostly unaffected. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/e843dea3-b56f-4373-a008-a0b718471fcc" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/1f9b75f2-0a88-4070-90fb-78d3c807144a" />



## With two degraders

In an attempt to lower the energy further will now add a degrader in between the fields that will hopefully lower the energy further to reach the energy regime needed for frictional cooling. 

* Pressure = 5 mbar
* Temperature = 290 K
* Input energy = 4 MeV 
* Degrader one = Mylar, 0.8 mm

<img width="796" height="277" alt="image" src="https://github.com/user-attachments/assets/4cbaa2e3-0f1f-4c15-9c81-e016dcce28c0" />


## Run one 

* Degrader two = 1 micron 

<details>

<summary>input.g4bl</summary>


```
physics muCool list=0 disable=Decay

trackcuts keep=mu+ maxTime=1e+9 steppingVerbose=1

param epsMax=1e-3

**********************************Parameters******************************************

param for_file=0

************************************Gas cell*******************************************
* cell dimensions in mm defined, and He-4 gas parameters defined

# how far from the start of the world the gas cell will begin
param cell_start=10.0

# length and radius dimensions
param -unset cell_length=1000.0
param -unset cell_radius=40.0

# Gas constant cm3*atm/K/mol
param R=82.056

# mass and temperature of He-4
param MHe=4.002602
param He_temp=290

# 60 mbar, converted to atm 
param -unset Pressure=5/1013 
param He_density=($Pressure*$MHe)/($R*$He_temp)

*****************************Fields*************************************************

# magnetic fields
param sol_inner_R=$cell_radius+0.1 
param sol_outer_R=$sol_inner_R+2

# electric field / MV/m
param -unset E_field_magnitude_back=3

param -unset factor_back=0.5
param -unset position_back=$cell_start+($cell_length*$factor_back)
param -unset field_len_back=$cell_length-($position_back-$cell_start)

# electric field / MV/m
param -unset E_field_magnitude_for=0.024

param -unset factor_for=0.5
param -unset position_for=$cell_start+($cell_length*$factor_for)
param -unset field_len_for=$cell_length-($position_for-$cell_start)

****************************Placing the gas cell*************************************

# define He-4 gas at some density and temperature
material He Z=2 A=$MHe state=g density=$He_density temperature=$He_temp pressure=$Pressure

# creating the gas cell and placing the cell
tubs gas_cell outerRadius=$cell_radius length=$cell_length*0.5 material=He color=0,1,0
place gas_cell z=$cell_start+($cell_length*0.5)/2

# creating the gas cell and placing the cell
tubs gas_cell_two outerRadius=$cell_radius length=$cell_length*0.5 material=He color=0,0,1
place gas_cell_two z=$cell_start*1.2+($cell_length)*0.75

*******************************Degrader parameters**************************************
* degrader thickness in mm

# in mm
param -unset degrader_thickness=0.80

param -unset degrader2_thickness=0.001

# in K
param degrader_temp=298

# defining the degrader and placing the degrader
tubs degrader outerRadius=$cell_radius length=$degrader_thickness material=MYLAR color=1,0,0 
place degrader z=0.9*$cell_start

# defining the degrader and placing the degrader
tubs degrader_two outerRadius=$cell_radius length=$degrader2_thickness material=MYLAR color=1,0,0 
place degrader_two z=$cell_start*1.1+$cell_length*0.5

*****************************Fields****************************************************

************************Electric field*************************************************
# want to have an artifical spike in the electric field at position along the cell

fieldexpr E_backward length=$cell_start+$cell_length*0.5 radius=$cell_radius Ez=-$E_field_magnitude_back 


fieldexpr E_forward length=$cell_start+$cell_length*0.5 radius=$cell_radius Ez=$E_field_magnitude_for 

place E_forward z=$cell_start*1.2+($cell_length)*0.75
place E_backward z=$cell_start+($cell_length*0.5)/2


*****************************Magnetic field********************************************

# defines the solenoidal field parameters, small offset used so that particle trakcs that 
# die on the solenoid are not included in the beamlossntuple

coil default material=Cu 

solenoid default alternate=1 color=0,1,0 kill=1

coil Focus1 innerRadius=$sol_inner_R outerRadius=$sol_outer_R length=$cell_length*2

# need a coil and current, coil defined above as Focus1
solenoid USFocus coilName=Focus1 current=1990 

# field lines shown in visualisation
fieldlines exit=1 center=0,0,$cell_start nLines=100

# adds the solenoid to the world
place USFocus z=($cell_length/2)+$cell_start


********************************Setting up the beam************************************

# mean momentum value chosen for Gaussian beam
param Ek=4 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-$cell_start sigmaX=0 sigmaY=0 meanMomentum=$P sigmaP=0.*$P nEvents=10000 particle=mu+

************************Setting up the tuples*****************************************

fieldntuple field file=field z=-10,1010,10 format=ascii

**************************zntuple*****************************************************

zntuple zloop=$cell_start:($cell_start+$cell_length):10 format=asciiExtended

***********************beamlossntuple trace profile***********************************

beamlossntuple $He_density filename=beamloss require=(z>$cell_start&&z<$cell_start+$cell_length&&(Pz*Pz+Py*Py+Px*Px)<0.0000000001&&PDGid==-13&&(x*x+y*y<$cell_radius*$cell_radius)) format=asciiExtended

profile filename=profile.txt particle=mu+ zloop=-$cell_start:($cell_start+$cell_length):10 coordinates=centerline

*****************************timentuples***********************************************

do tim 0 2500
  timentuple time_output file=time_output time=$tim format=asciiExtended referenceParticle=1
enddo 

```



</details>

<img width="396" height="267" alt="image" src="https://github.com/user-attachments/assets/efd3671d-9051-4255-81b6-1585d1f63a26" />

<img width="396" height="267" alt="image" src="https://github.com/user-attachments/assets/eb17733e-66ac-4805-939e-f8ed96565c65" />

After separating the muons by energy can see that the introduction of the one micron degrader has stopped the muons that were previously reaching below 1 keV, this suggests to capture more muons will need a thicker degrader that can slow more of the high energy muons to below 50 keV so they can be captured. 

| Thickness of second degrader (microns) | Energy range | Number of entries in file |
| --------------------------------------- | ------------ | ------------------------- |
| 0.001 | E < 1 keV | 0 |
|0.001 | E < 50 keV | 249 |
| 0.001 | E > 50 keV | 7925 |

at z = 520 mm 

| Thickness of second degrader (microns) | Energy range | Number of entries in file |
| --------------------------------------- | ------------ | ------------------------- |
| 0.001 | E < 1 keV | 5 |
|0.001 | E < 50 keV | 321 |
| 0.001 | E > 50 keV | 7880 |


### Impact of E-fields and one micron degrader placed at 510 mm 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/43176a95-03b7-43a6-9b8d-c4bc9916129a" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/f27ac1f4-cef1-470d-8ec0-5daf6bda4b4c" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/22cc70aa-1389-4aa0-8680-fd050153d76b" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/317d1c9c-2275-49a4-8304-325fb025c1f0" />


## Run two 

* Degrader two = 10 microns 

This shows the results for 10 microns between the two cells, from these can see that very few muons are able to make it below 1 keV to the end of the cell at 1010 mm, there are some in the energy versus time gif that seem to be able to reach it but they stop before 1010 mm instead there seems to be a group that are just above 1 keV. This suggests this degrader is too thick, or that the frictional cell should start sooner. 

<details>

<summary>input.g4bl</summary>

```
physics muCool list=0 disable=Decay

trackcuts keep=mu+ maxTime=1e+9 steppingVerbose=1

param epsMax=1e-3

**********************************Parameters******************************************

param for_file=0

************************************Gas cell*******************************************
* cell dimensions in mm defined, and He-4 gas parameters defined

# how far from the start of the world the gas cell will begin
param cell_start=10.0

# length and radius dimensions
param -unset cell_length=1000.0
param -unset cell_radius=40.0

# Gas constant cm3*atm/K/mol
param R=82.056

# mass and temperature of He-4
param MHe=4.002602
param He_temp=290

# 60 mbar, converted to atm 
param -unset Pressure=5/1013 
param He_density=($Pressure*$MHe)/($R*$He_temp)

*****************************Fields*************************************************

# magnetic fields
param sol_inner_R=$cell_radius+0.1 
param sol_outer_R=$sol_inner_R+2

# electric field / MV/m
param -unset E_field_magnitude_back=3

param -unset factor_back=0.5
param -unset position_back=$cell_start+($cell_length*$factor_back)
param -unset field_len_back=$cell_length-($position_back-$cell_start)

# electric field / MV/m
param -unset E_field_magnitude_for=0.024

param -unset factor_for=0.5
param -unset position_for=$cell_start+($cell_length*$factor_for)
param -unset field_len_for=$cell_length-($position_for-$cell_start)

****************************Placing the gas cell*************************************

# define He-4 gas at some density and temperature
material He Z=2 A=$MHe state=g density=$He_density temperature=$He_temp pressure=$Pressure

# creating the gas cell and placing the cell
tubs gas_cell outerRadius=$cell_radius length=$cell_length*0.5 material=He color=0,1,0
place gas_cell z=$cell_start+($cell_length*0.5)/2

# creating the gas cell and placing the cell
tubs gas_cell_two outerRadius=$cell_radius length=$cell_length*0.5 material=He color=0,0,1
place gas_cell_two z=$cell_start*1.2+($cell_length)*0.75

*******************************Degrader parameters**************************************
* degrader thickness in mm

# in mm
param -unset degrader_thickness=0.80

param -unset degrader2_thickness=0.01

# in K
param degrader_temp=298

# defining the degrader and placing the degrader
tubs degrader outerRadius=$cell_radius length=$degrader_thickness material=MYLAR color=1,0,0 
place degrader z=0.9*$cell_start

# defining the degrader and placing the degrader
tubs degrader_two outerRadius=$cell_radius length=$degrader2_thickness material=MYLAR color=1,0,0 
place degrader_two z=$cell_start*1.1+$cell_length*0.5

*****************************Fields****************************************************

************************Electric field*************************************************
# want to have an artifical spike in the electric field at position along the cell

fieldexpr E_backward length=$cell_start+$cell_length*0.5 radius=$cell_radius Ez=-$E_field_magnitude_back 


fieldexpr E_forward length=$cell_start+$cell_length*0.5 radius=$cell_radius Ez=$E_field_magnitude_for 

place E_forward z=$cell_start*1.2+($cell_length)*0.75
place E_backward z=$cell_start+($cell_length*0.5)/2


*****************************Magnetic field********************************************

# defines the solenoidal field parameters, small offset used so that particle trakcs that 
# die on the solenoid are not included in the beamlossntuple

coil default material=Cu 

solenoid default alternate=1 color=0,1,0 kill=1

coil Focus1 innerRadius=$sol_inner_R outerRadius=$sol_outer_R length=$cell_length*2

# need a coil and current, coil defined above as Focus1
solenoid USFocus coilName=Focus1 current=1990 

# field lines shown in visualisation
fieldlines exit=1 center=0,0,$cell_start nLines=100

# adds the solenoid to the world
place USFocus z=($cell_length/2)+$cell_start


********************************Setting up the beam************************************

# mean momentum value chosen for Gaussian beam
param Ek=4 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-$cell_start sigmaX=0 sigmaY=0 meanMomentum=$P sigmaP=0.*$P nEvents=10000 particle=mu+

************************Setting up the tuples*****************************************

fieldntuple field file=field z=-10,1010,10 format=ascii

**************************zntuple*****************************************************

zntuple zloop=$cell_start:($cell_start+$cell_length):10 format=asciiExtended

***********************beamlossntuple trace profile***********************************

beamlossntuple $He_density filename=beamloss require=(z>$cell_start&&z<$cell_start+$cell_length&&(Pz*Pz+Py*Py+Px*Px)<0.0000000001&&PDGid==-13&&(x*x+y*y<$cell_radius*$cell_radius)) format=asciiExtended

profile filename=profile.txt particle=mu+ zloop=-$cell_start:($cell_start+$cell_length):10 coordinates=centerline

*****************************timentuples***********************************************

do tim 0 2500
  timentuple time_output file=time_output time=$tim format=asciiExtended referenceParticle=1
enddo 

```


</details>

<img width="398" height="292" alt="image" src="https://github.com/user-attachments/assets/3ae70098-88c6-4af7-a8a4-2678c255e383" />

<img width="398" height="292" alt="image" src="https://github.com/user-attachments/assets/adece061-7132-4ea4-8e49-8ae9ddb77b65" />

![energy_v_time_log](https://github.com/user-attachments/assets/0c39ba34-c5c0-4983-860b-91f4053a178a)

![energy_v_time_log_coded](https://github.com/user-attachments/assets/ef376657-fba9-4040-b4be-75b329af5296)


### Impact of E-field and 10 micron degrader

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/d5e8930c-aa1f-465c-a266-2830843ced6e" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/95c2ccb1-4eaa-47d4-b46e-23fb87bb55f9" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/02c854f9-d3ae-45a6-b5c9-32fac5cee668" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/37c8a2e9-6cc5-455c-beaf-a8ff09ca5b7a" />


## Run three 

To check whether a smaller thickness would be better chose to do five microns between the two cells to see if the number of muons at the equilibrium energy increased. 

* Degrader two = 5 microns 

<img width="366" height="267" alt="image" src="https://github.com/user-attachments/assets/5a5fa2a5-25b9-4a2d-b74e-ac90b160c785" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/cab3c9aa-e8b0-4115-8d94-01ffd7c3b5ed" />


This did not increase the number of muons that were able to get to less than 1 keV, but looking at how the field was defined there is a negative field over the degrader into the frictional section, and so muons may be losing more energy from this field and not being able to make it through. And so will run again but with a positive field over the degrader. 

## Run four

* Degrader two = 5 microns 

Saw that the backwards E field was acting while the muons were going through the mylar and so have it that the positive e field starts while they go through the mylar. From the average it looks that the muons are not reaching low enough energy but from the energy versus time gif it seems that some of the muons are reaching equilibrium just after a while

<img width="370" height="262" alt="image" src="https://github.com/user-attachments/assets/53aedb33-148a-4a4c-a465-30416209f371" />

<img width="370" height="262" alt="image" src="https://github.com/user-attachments/assets/5c39f619-34a6-4088-ade3-8e87dc9f775b" />

## At z = 520 mm 

| Thickness of second degrader (microns) | Energy range | Number of entries in file |
| --------------------------------------- | ------------ | ------------------------- |
| 0.005 | E < 1 keV | 2795 |
|0.005 | E < 50 keV | 3044 |
| 0.005 | E > 50 keV | 6232 |

## At z = 770 mm 

| Thickness of second degrader (microns) | Energy range | Number of entries in file |
| --------------------------------------- | ------------ | ------------------------- |
| 0.005 | E < 1 keV | 2745 |
|0.005 | E < 50 keV | 2950 |
| 0.005 | E > 50 keV | 6200 |

## At z = 1010 mm 

| Thickness of second degrader (microns) | Energy range | Number of entries in file |
| --------------------------------------- | ------------ | ------------------------- |
| 0.005 | E < 1 keV | 2611 |
|0.005 | E < 50 keV | 2797 |
| 0.005 | E > 50 keV | 6156 |

### Distributions over the cell

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/20ff6181-e842-456f-a812-ef854d79a020" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/e4df51cc-3e57-4546-b4a1-6b0ae26816d3" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/446ef9ac-dc40-489c-af56-7a432bc057fb" />


![energy_v_time_log](https://github.com/user-attachments/assets/e2055ae2-9dd6-4faa-a363-7c036cc2520a)

## Run five

* Degrader two = 1 micron 

<img width="370" height="265" alt="image" src="https://github.com/user-attachments/assets/737934e9-86d1-464d-8deb-577d9e290a19" />

<img width="370" height="265" alt="image" src="https://github.com/user-attachments/assets/3237dcf1-97a3-4d75-acf7-7f5d506b92c6" />


### Distributions over the cell 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/dea7a3a4-5457-46dc-b55a-f2e0abe8bfc4" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/69915216-5010-4061-95fe-c946d01f4947" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/aad044ef-c168-4f15-a1e0-bd093d9568e8" />



## At z = 520 mm 

| Thickness of second degrader (microns) | Energy range | Number of entries in file |
| --------------------------------------- | ------------ | ------------------------- |
| 0.001 | E < 1 keV | 588 |
|0.001 | E < 50 keV | 775 |
| 0.001 | E > 50 keV | 6554 |

## At z = 770 mm 

| Thickness of second degrader (microns) | Energy range | Number of entries in file |
| --------------------------------------- | ------------ | ------------------------- |
| 0.001 | E < 1 keV | 607 |
|0.001 | E < 50 keV | 764 |
| 0.001 | E > 50 keV | 6523 |

## At z = 1010 mm 

| Thickness of second degrader (microns) | Energy range | Number of entries in file |
| --------------------------------------- | ------------ | ------------------------- |
| 0.001 | E < 1 keV | 579 |
|0.001 | E < 50 keV | 727 |
| 0.001 | E > 50 keV | 6485  |

![energy_v_time_log](https://github.com/user-attachments/assets/e203981c-833a-493e-830c-149eb91b2cda)





