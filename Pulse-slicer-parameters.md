# Pulse slicer parameters 

The pulse slicer main parameters were +40kV to -40kV within 10ns, so want to optimise by varying the timings of the fields, and then also timings with the pressure of helium used. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/3b9d6b06-0bfe-45f3-a60b-18d1b81f0c7a" />

## Working out how to change timings of the fields 

Made an input file with just the beam file and electric field to check can change the electric fields easily, so that change the right parameter for the optimiser. Using the input file shown in the snippet below it produced the field versus time plot, the flat top of the fields was controlled by the offset of the positive field. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/de416125-994b-4a58-b001-a23136774c09" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/f603007c-a517-4a7f-971b-aae52d059f61" />


```
physics muCool disable=Decay # Muon decays are switched off

param epsMax=0.001

param -unset cell_length=1000 cell_radius=40
param -unset ez=0.04

param -unset ramp_up=10
param -unset neg_flatop=1000

param beam_filename=beam.txt

beam ascii filename=$beam_filename beamZ=-10

fieldexpr negative_field length=$cell_length radius=$cell_radius Ez=-$ez time=t/$ramp_up tmin=0 tmax=$ramp_up timeOffset=0

fieldexpr pos_field length=$cell_length radius=$cell_radius Ez=$ez time=t/$ramp_up tmin=0 tmax=2*$ramp_up timeOffset=$neg_flatop

place negative_field z=$cell_length/2
place pos_field z=$cell_length/2

fieldntuple field file=field t=0.0,2000.0,5.0 z=0,1000,10 format=ascii

```

## Using the optimiser 

<details>

<summary>input.g4bl</summary>

```
physics muCool disable=Decay # Muon decays are switched off
trackcuts keep=mu+ maxTime=2000.0

param epsMax=0.001

param -unset cell_length=1000 cell_radius=40
param -unset ez_pos=0.04
param -unset ez_neg=0.04

param -unset ramp_up=10
param -unset neg_flatop=1000

param cell_start=10

param beam_filename=beam.txt

############################# helium ########################################

# mbar to atm 
param -unset press_mbar=100
param -unset Pressure=$press_mbar/1013 
param -unset He_temp=293
param MHe=4.002602
param R=82

param he_density=($Pressure*$MHe)/($R*$He_temp)
material He Z=2 A=4.0026 density=$he_density state=g

tube helium_volume outerRadius=$cell_radius length=$cell_length material=He

place helium_volume z=10+$cell_length/2

############################ beam stop ######################################

tube beam_stop outerRadius=1000 length=99.999 material=Be kill=1

place beam_stop z=$cell_length+50

############################ fields #########################################

############################ electric fields ################################ 

fieldexpr negative_field length=$cell_length radius=$cell_radius Ez=-$ez_neg time=t/$ramp_up tmin=0 tmax=$ramp_up timeOffset=0

fieldexpr pos_field length=$cell_length radius=$cell_radius Ez=$ez_pos time=t/$ramp_up tmin=0 tmax=2*$ramp_up timeOffset=$neg_flatop

place negative_field z=10+$cell_length/2
place pos_field z=10+$cell_length/2

fieldntuple field file=field t=0.0,2000.0,5.0 z=0,$cell_length,10 format=ascii

############################# magnetic fields ###############################

fieldmap HIFImap filename=HIFI_2D_symm.BLFieldMap

# field lines shown in visualisation
fieldlines exit=1 center=0,0,10 nLines=100

place HIFImap z=(10+$cell_length/2) current=5

############################# beam ##########################################

beam ascii filename=$beam_filename beamZ=0

############################# zntuples ######################################

zntuple zloop=$cell_start:($cell_start+$cell_length):10 format=asciiExtended

############################# timentuples ###################################

do tim 0 3000
  timentuple time_output file=time_output time=$tim format=asciiExtended referenceParticle=1
enddo 




```


</details>

First will make the optimiser to change the flat top time for the negative field, once this has been implemented can optimise on magnitude of the fields and pressure combinations. 

To alter the python script will need to change the bounds to the timings wanted. After running the optimiser it became apparent that needed to optimise the input file a bit more before running the python optimiser. There were some problems such as none of the candidates simulated gave good efficiencies this could be for a number of reasons such as 

* The distance over which the negative field acted 
* The magnitude of the negative field/input energy of the muons (how many were below 50 keV)
* Density of helium used

## Optimisations run that did not give good candidates 

Both optimisations below gave efficiencies that are way too low, this suggests that the set up is not ideal. The main two problems may be that the negative field is acting for too long and for too large a distance because there are few muons that can be slowed enough by it to produce low energy muons, and if it is on for too long these muons will not be able to reach the positive field to be frictionally cooled. 

### Optimising timings 

* Kept the pressure constant, and the electric field magnitudes 
* Pressure = 100 mbar Temp = 290 K and Ez = +/- 40 kV (over 1000 mm)

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/ca6a58ce-d4ea-4e34-889e-97884e3cbc4a" />

### Optimising timings and field 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/04cc72da-5319-40bc-ae44-d1bd58042f22" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/9a683b6d-73b4-44cf-80f3-e78c2e8fe8e3" />

### Modifying distance over which the negative field acts 

This was after realising that the if 40 kV is applied over 1000 mm then it is only after the 1000 mm will the muons lose 40 kV, this means when the positive field is turned on the low energy muons may not be able to be affected and be frictionally cooled. Below shows the gif for -40 kV acting over half the cell (0.5 m) instead of the full cell (1 m). This was with the same pressure (100 mbar) and negative field (40 kV) as was simulated above and it looks like an improvement already. The efficiency plots take the muons that are just below 1 keV and so will contain muons that are a very low energy, this may be affecting the efficiency values. It is also apparent that the efficiency drops after 500 mm, this may be because this is the distance over which the negative field acts and on the other half of the cell there is no field until after 1000 ns, so any muons that make it past 500 mm in less than 1000 ns will be slowed and stopped by the helium because there is no field to accelerate them. This suggests that the time is far too long for the slow muons. 

<img width="373" height="263" alt="energy_v_time_log" src="https://github.com/user-attachments/assets/29cdc63b-835a-4420-afdb-a61f0275554d" />
<img width="373" height="263" alt="energy_v_z_log" src="https://github.com/user-attachments/assets/bca32f54-d6b8-4502-afe7-d5f12224532c" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/b9d72f8c-0dd5-4e10-ac30-1dbf8e36df7e" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/718580c2-0205-4b62-86d8-17bae64541c5" />


### Modifying the timing over which the negative field acts 

From previous simulations was concerned that the negative field was acting for too long, flat top of 1000 ns, and so decided to shorten it by simulating a 10 ns flat top. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/b40370e7-98dc-48d2-a6a5-071ed036febf" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/9d36dcf6-69c7-4299-be67-2fff1cb8382d" />

Ran both pressures shown below with a 10 ns flat top and it looks like the 50 mbar has more low energy muons than the 100 mbar, suggests that the 100 mbar is too high for this electric field. Think that the 100 mbar has a more stable efficiency than that compared to 50 mbar because the 50 mbar equilibrium energy is higher and so the low energy muons move faster therefore may transit the cell, and will no longer be counted in the efficiency. 

### 100 mbar 

<img width="373" height="263" alt="energy_v_time_log" src="https://github.com/user-attachments/assets/bdb0731b-89b0-437a-9e74-22cc58a3767b" />
<img width="373" height="263" alt="energy_v_z_log" src="https://github.com/user-attachments/assets/ee075482-3abf-4cf9-a068-8e15c4862dbf" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/b43e972b-8f97-40ec-99c3-c132acd5c319" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/4c4f2746-b387-44b1-a87b-9333b00fd370" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/51031e91-b4e2-4114-911d-c8551c8fe7c2" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/4139f2e4-200e-4edc-b9e9-574a7f5ecbe6" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/71e025bc-a24b-4555-abd0-841c13b01242" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/8f86345a-3749-429b-b1a1-d3657f864125" />


### 50 mbar 

<img width="373" height="263" alt="energy_v_time_log" src="https://github.com/user-attachments/assets/ae4b7b11-aac9-46bc-9d2f-0180b07e14e3" />
<img width="373" height="263" alt="energy_v_z_log" src="https://github.com/user-attachments/assets/4a06a67c-bf28-4557-be89-c1bb03ce9b43" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/e8a3bc65-f5de-4ad7-81e8-4147e7bacde7" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/0063918f-f8de-4830-92fa-e3b5bcc41917" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/5008172c-be22-4230-8ff8-402f759002ed" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/99c9eadd-0014-46ac-8211-28da8846bf85" />


## Calculating how long it takes different energies to move over 0.5 and 1 m

This did not take into account slowing from the helium because it is assumed that the density chosen (100 mbar at 290 K) will not slow them significantly in 500 mm. The time each takes is hopefully an indication of the best timing for the negative field. If the maximum energy that -40 kV can affect so that it can then be frictionally cooled is 80 keV, then think the field should act for as long as it takes 80 keV muon to travel 500 mm because hopefully by the 500 mm it should have lost 40 keV. 

| Energy of muon | Time taken to travel 0.5 m (ns) | 
| -------- | -------- |
| 0.76 MeV (mean energy of the beam file) | 14 | 
| 0.5 MeV | 14 | 
| 80 keV | 42 | 
| 50 keV | 54| 
|10 keV  | 121 | 

Ran different flat top times of the negative field to see if this would help with efficiency, for the efficiencies shown below chose to find the number of muons between 0.1 eV and 1 keV. Though it was meant to improve the efficiency each of the flat tops seem to be the same. The energy distribution at 1000 ns for each of the flat tops seemed to be very low. This might mean that the density was too high for the electric field. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/d86d5786-70a4-495f-af8a-d7362b1ed444" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/c63cca24-cd0f-42a9-b742-8a15c022cf94" />

### No negative electric field 

Wanted to see if the negative electric field was contributing to the efficiency of the scheme because the flat top time didn't seem to be impacting the cell as much. From the plots below can see that the efficiency is very similar and suggests that the negative field is not contributing heavily to the efficiency. The energy distribution at 1000 ns also looks the same as those above. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/f2d6050c-fcac-4c76-8c5c-2c0d6358df8b" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/8b5f905c-79d4-4c85-8c55-97d020308ca0" />

### No fields 

Wanted to see what happened without any field on to check that the efficiency of the scheme was related to the density of the helium used. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/52becb2b-07a2-4631-accf-df8b1af624c0" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/e27e8504-0fa5-487e-9cbf-9d3f94403026" />


### Higher negative fields 

To see if the negative field was having an affect increased the negative field because the different flat top values did not have a difference on the efficiency of the system. 

### Ez = - 1 MV/m (- 0.5 MV)

Had 1 MV/m over 500 mm and this has increased the efficiency of the system considerably reaching an efficiency ~ 12 % 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/fac6682b-ca65-4f26-a217-fc58d84e6845" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/44bd1234-a2f2-4aad-b397-b6fe59f6e2b8" />


## Lower densities 

To attempt to see the relevance of the density checked 50, 25 and 10 mbar, because suspected that this was the key parameter affecting the efficiency of each of the cells. From the plots below can see that the efficiency decreases as the pressure is decreased. The mean energy of the distribution increases as the pressure decreases as expected because the field was the same for each - 40 kV. The distributions narrow as the pressure decreases, there are also peaks that appear in very low energies, below 0.1 eV, this may be related to the bug within the muCool code. 
### 50 mbar 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/123bca6c-be55-418f-b7ca-e48af3f6cf7b" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/08153623-e589-4d8b-9271-1839901ca6f3" />

### 25 mbar 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/43611d95-ff48-4ef7-9c00-f80bba127f00" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/f8d6e109-907f-4511-ab21-1a699687e0ed" />

### 10 mbar 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/2b9b3262-93f8-4901-a6ea-331d08468d0b" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/5adf176f-3e5d-4197-88d0-0c6b4e7d4720" />

## Change you reduce z spread? 

Wanted to reduce the z spread because this will improve the time spread and mean the muons could reach a potential sample after the end of the cooling cell. 

### 250 mm 

Tried to do this by reducing the cooling cell, because then the muons will hopefully traverse the cell quicker and therefore reduce the z spread. Can see that the energy distribution is about 100 eV instead of very low ~ eV energy. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/0b7df0b3-0224-4a4b-b2f9-9c958d0bb5b7" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/76c99652-57fc-449f-9904-d04b7c731b97" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/fd436c7e-bcb4-4a42-a0e9-c98878d08282" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/f0a0ec18-a61d-4e27-97de-7ec9e87f9520" />


### Higher field 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/4d7aab47-0459-4c8c-a43a-9699550be1df" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/62743982-e20c-4f2a-92d7-1504d97534eb" />

## Optimising the timings once again 

This optimisation is different to the previous optimisation because instead of 100 mbar 50 mbar was used because it was suggested from above that it would give a higher equilibrium energy because the pressure is lower. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/d091e79e-4e31-498d-afed-ada3401f0cb1" />

## Efficiencies of certain flat tops

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/24564687-8095-41ed-abc6-063a0cf1a3e3" />


## What is impacting z spread? 

* The pressure and electric field combination 
* The distance over which both the fields act 


## Attempt to find the ideal beam input 

For the frictional cooling section need as many muons to be below 50 keV, so want to see what the ideal beam would be that would maximise number of muons that can be captured by the regime. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/6cf66e22-3c73-41e0-a00f-0dafb5a2309c" />

## Gaussian beams 

The maximum negative electric field that the pulse slicer can give is 40 kV and so have first tried a 80 keV gaussian beam with a 2 % momentum spread, this is so the vast majority can lose enough energy to be below 50 keV which would allow them to be frictionally cooled. 

## 1000 ns flat top 

This flat top was too long as shown by the gif below, but from this can't easily see what a better time would be

<img width="640" height="480" alt="energy_v_time_log" src="https://github.com/user-attachments/assets/dc488982-c536-48f0-a683-67d9456a34fd" />

To see how the energy changes as the time of the simulation goes will use the timentuples 

## 40 ns flat top 

Can see that the low energy muons are swept in the right direction but they seem to disappear when the muon goes above 2000 ns, which not sure why. 

<img width="640" height="480" alt="energy_v_time_log" src="https://github.com/user-attachments/assets/3d7516fb-77e3-4289-9891-576e3d5dcf84" />

## 25 ns flat top 

## 20 ns flat top 

## 15 ns flat top 

## 10 ns flat top 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/15e9ebe5-e82d-4b47-805e-9ba303c91797" />


## Parameters that affect the efficiency of low energy muons produced 

For the pulsed scheme to work best for the pulse slicer parameters the following parameters are important, will fix some of the parameters and then sample the others so that can hopefully find the best combination of the parameters. For the input beam will for now be using an 80 keV beam because then we can see what the best combination is for the muons that could lose enough energy to be frictionally cooled. 

* Distance the positive and negative electric fields act over 
* Density of the helium used 
* Timings of the positive and negative fields 
* Magnitude of the negative field 
* Input energy of the muons 


