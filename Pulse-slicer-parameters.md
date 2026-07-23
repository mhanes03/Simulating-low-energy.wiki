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

To alter the python script will need to change the bounds to the timings wanted. After running the optimiser it became apparent 

### Modifying distance over which the negative field acts 

* This was after realising that the if 40 kV is applied over 1000 mm then it is only after the 1000 mm will the muons lose 40 kV, this means when the positive field is turned on the low energy muons may not be able to be affected and be frictionally cooled. 


<img width="640" height="480" alt="energy_v_time_log" src="https://github.com/user-attachments/assets/29cdc63b-835a-4420-afdb-a61f0275554d" />

### Modifying the timing over which the negative field acts 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/b40370e7-98dc-48d2-a6a5-071ed036febf" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/9d36dcf6-69c7-4299-be67-2fff1cb8382d" />


### 100 mbar 
<img width="640" height="480" alt="energy_v_time_log" src="https://github.com/user-attachments/assets/bdb0731b-89b0-437a-9e74-22cc58a3767b" />

### 50 mbar 

<img width="640" height="480" alt="energy_v_time_log" src="https://github.com/user-attachments/assets/ae4b7b11-aac9-46bc-9d2f-0180b07e14e3" />


## Attempt to find the ideal beam input 

For the frictional cooling section need as many muons to be below 50 keV, so want to see what the ideal beam would be that would maximise number of muons that can be captured by the regime. 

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


