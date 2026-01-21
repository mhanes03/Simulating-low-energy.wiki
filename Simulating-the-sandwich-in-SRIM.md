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

* Compared to the degraders the helium doesn't seem to be that effective in losing energy but instead loses some energy but broadens the distribution significantly when compared to the degraders. 
* This suggests it may be more effective to have more degrader than helium in this energy range. 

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

To estimate the thickness of mylar needed to lose 0.76 MeV from 0.8 MeV so the resulting muons would be at an energy ~ 40 keV the thickness was estimated to be 60 microns. The stopping power was estimated to be ~ $90 \ MeV \ cm^2/g$. But when running this through TRIM replacing the 50 microns with the 60 microns there were no muons transmitted through the last degrader. This suggests cannot go much thicker than 50 microns. 

## Trying different thicknesses of degraders 

* Sampled between 970 microns and 1000 microns in steps of five microns
* Each the distributions are shown below, and then compared the promising distributions to see what the optimum thickness was. The optimum thickness being the one that shifts the distribution as left as possible so that the muons are closer to the acceptance energy of the frictional cooling regime.  

<img width="414" height="242" alt="image" src="https://github.com/user-attachments/assets/c01dd69a-a88a-46d1-9eb1-b75426d3fa24" />

### 0.97 mm 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/31d15f4f-2552-470e-8c53-12bb16f81bc9" />

### 0.975 mm 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/a20a619a-9b87-485b-9ee0-6af4d3f08b78" />

### 0.98 mm

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/d576e1b3-bbbd-4fba-90e4-c60f52c92c47" />

### 0.985 mm

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/ec880bee-9036-43c8-b84a-27962253c8de" />

### 0.99 mm

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/e697ed7a-7536-42c2-9345-1ec48378a431" />

### 0.995 mm

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/fbfbb9ca-1a31-463d-8172-ec255d343afc" />

### 1.0 mm

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/e4089d1a-d920-4888-ac94-b9b4d14c7dde" />

## Comparisons 

* From the first three can see that 0.975 mm has shifted more muons below 1 MeV than 0.97 mm and 0.98 mm and so is the best out of these three values

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/e5cf5bc4-4495-4af7-b04e-10e7136e4a9d" />

* 0.975 and 0.985 mm are similar but 0.985 mm has a few more below 1 MeV than 0.975 mm so suggests it is slightly better for lowering the energy 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/dffe8f9c-f232-4133-807d-130f9ce878e3" />

* Both 0.99 and 0.995 mm don't increase the number less than 1 MeV compared to 0.975 and 0.985 mm 
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/79a90e55-c706-47ca-aa6e-d7cae742cf8d" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/d8505855-722e-4c29-b463-6ece5926b450" />

* From these distributions 1.0 mm seems to be the most promising thickness because it has larger bars than both 0.975 and 0.985 mm below ~ 0.75 MeV and less above this energy. This means there are more muons closer to the energy range wanted, and 1.0 mm has an efficiency of ~ 80 %. This suggests that everything to the left of $\mu - \sigma$ is what has stopped and not been transmitted through the degrader.

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/c776645b-402c-48ef-b2d0-3c0e3c9dea09" />


* To check the 1.0 mm thickness ran 1.1 mm thickness of mylar
* Muons do make it through at this thickness but the amplitude is much lower as 1 mm has 80 % muons making it through and 1.1 mm has 14 % 

### 1.1 mm 

* Muons were still transmitted but with only 14 % of the initial muons making it through. This may because only the higher energy muons (E > 4 MeV) are making through.
* The range values for muons greater than or equal to 4 MeV are shown below. The 14 % making it through are most likely the muons that lie greater than one standard deviation from the mean, so all muons above 4.08 MeV to 4.24 MeV as the range values for 4.1 and 4.2 MeV match a degrader thickness of 1.1 mm. It is also approximately the percent you would expect in a normal distribution above one standard deviation from the mean. 

 | Energy (MeV) | Range (mm)|
| ------------------------- | ----- |
| 4.0  | 1.02 |
|  4.1  | 1.06 |
|  4.2  | 1.11 |

* The distribution though has the vast majority of muons less than 1 MeV

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/924931d4-430f-44a0-ae13-b14777167dc9" />

## Placing into a frictional cooling cell 

<details>

<summary>input.g4bl</summary>


```
physics muCool list=0 disable=Decay

trackcuts keep=mu+ maxTime=1e+9 steppingVerbose=1

param epsMax=1e-3

**********************************Parameters******************************************

param beam_filename=beam.txt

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
param -unset E_field_magnitude_for=0.024

****************************Placing the gas cell*************************************

# define He-4 gas at some density and temperature
material He Z=2 A=$MHe state=g density=$He_density temperature=$He_temp pressure=$Pressure

# creating the gas cell and placing the cell
tubs gas_cell outerRadius=$cell_radius length=$cell_length material=He color=0,1,0
place gas_cell z=$cell_start+(($cell_length)*0.5)

*******************************Degrader parameters**************************************

*****************************Fields****************************************************

************************Electric field*************************************************

fieldexpr E_forward length=$cell_length radius=$cell_radius Ez=$E_field_magnitude_for 

place E_forward z=$cell_start+(($cell_length)*0.5)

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

beam ASCII file=$beam_filename beamZ=-$cell_start

************************Setting up the tuples*****************************************

fieldntuple field file=field z=-10,1010,10 format=ascii

**************************zntuple*****************************************************

zntuple zloop=$cell_start:($cell_start+$cell_length):10 format=asciiExtended

***********************beamlossntuple trace profile***********************************

beamlossntuple $He_density filename=beamloss require=(z>$cell_start&&z<$cell_start+$cell_length&&(Pz*Pz+Py*Py+Px*Px)<0.0001&&PDGid==-13&&(x*x+y*y<$cell_radius*$cell_radius)) format=asciiExtended

profile filename=profile.txt particle=mu+ zloop=-$cell_start:($cell_start+$cell_length):10 coordinates=centerline

*****************************timentuples***********************************************

do tim 0 2500
  timentuple time_output file=time_output time=$tim format=asciiExtended referenceParticle=1
enddo 


```


</details>


<img width="649" height="354" alt="image" src="https://github.com/user-attachments/assets/1d171de2-c4fb-4a08-a070-3a4e55495a8d" />

### 1 mm as the degrader thickness

* Wanted to check how well the python script was able to convert the transmit file and so plotted the energy distributions together 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/8d815ae0-1f0b-4abd-9075-08f046256627" />

![energy_v_time_log](https://github.com/user-attachments/assets/ff2b149d-478e-4973-af41-05a752941f5d)

## Chris' input file

* Put the beam file generated from TRIM data into Chris' input file that uses RF pulses, leaving the parameters as he set it initially 

<details>

<summary>cooling.g4bl</summary>


```
# The lattice file fires a beam of muons through a cell. First the beam gets
# slowed by a decelerating pulse, which stops the muons. Then the beam gets
# reaccelerated by a second pulse, which picks the muons up and reaccelerates
# them. The aim is that the muons "surf" the second pulse, at about 0.5 % speed of
# light, so that they stay at the frictional cooling velocity.
#
# This is not carefully optimised - feel free to mess with the parameters
#

# Helium density
param density_factor=0.09850939157313293
# physics and administrative parameters
param epsMax=1e-3
param c_light=300 # mm/ns
param beam_filename=beam.txt
param do_zntuple=1
param maxStep=100.0
param maxTimeStep=10.0
param steppingVerbose=1
param epsMax=0.001

# Controls the reacceleration pulse
param rf1_pulse_beta_rel=0.00490544908709229 # speed at which the rf pulse moves along device [fraction of c_light]
param dt1_device=227.49108377938842 # ns, time before rf starts switching on
param dt1_ramp_up=10 # ns, time for ramp up of each rf cell
param dt1_flattop=794.5142430129165 # ns. flat top time for each rf cell
param dt1_ramp_dn=10 # ns, time for ramp down of each rf cell
param ez1=0.048244131049280665 # MV/m
param zoff1=0.0 # mm

# Controls the deceleration pulse (at the moment ez set to 0 - i.e. no deceleration)
param rf2_pulse_beta_rel=10.0 # speed at which the rf pulse moves along device [fraction of c_light]
param dt2_device=0.0 # ns, time before rf starts switching on
param dt2_ramp_up=10 # ns, time for ramp up of each rf cell
param dt2_flattop=10000.0 # ns. flat top time for each rf cell
param dt2_ramp_dn=10 # ns, time for ramp down of each rf cell
param ez2=-0.008746886612301937 # MV/m
param zoff2=770.6403592099562 # mm

# Cell parameters
param full_length=1000 # mm, length of the entire device
param rf_length=10 # mm, length of an individual rf cell
param n_cells=100
param n_events=1000

physics muCool disable=Decay # Muon decays are switched off
trackcuts steppingVerbose=$steppingVerbose keep=mu+ maxTime=2000.0

reference particle=mu+ beamZ=0.0 referenceMomentum=1.0

# helium volume - note there is no beam pipe (muons can wander off in radial
# direction, not realistic!)
material He Z=2 A=4.0026 density=1.663e-04*$density_factor state=g
tube helium_volume outerRadius=100 length=1000 material=He
beam ascii filename=$beam_filename beamZ=-10
fieldexpr bz length=1000 width=100 height=100 Bz=2.0

tube beam_stop outerRadius=1000 length=99.999 material=Be kill=1


place helium_volume z=500
place beam_stop z=1050
place bz z=500


# the reacceleration pulse
do i 0 $n_cells
    # make a ramp from 0 to +1 followed by flattop (infinitely long)
    fieldexpr rfup$i length=$rf_length width=100 height=100 Ez=+$ez1 tmin=0.0 tmax=$dt1_ramp_up time=t/$dt1_ramp_up \
              timeOffset=$dt1_device+$rf_length*($i+0.5)/$c_light/$rf1_pulse_beta_rel
    # make a ramp from 0 to -1 followed by flattop (infinitely long); sum to 0 in combination
    fieldexpr rfdn$i length=$rf_length width=100 height=100 Ez=-$ez1 tmin=0.0 tmax=$dt1_ramp_dn time=t/$dt1_ramp_dn \
              timeOffset=$dt1_device+$dt1_ramp_up+$dt1_flattop+$rf_length*($i+0.5)/$c_light/$rf1_pulse_beta_rel
    place rfup$i z=$rf_length*($i+0.5)+$zoff1
    place rfdn$i z=$rf_length*($i+0.5)+$zoff1
enddo

# the deceleration pulse
do i 0 $n_cells
    # make a ramp from 0 to +1 followed by flattop (infinitely long)
    fieldexpr rfup$i length=$rf_length width=100 height=100 Ez=+$ez2 tmin=0.0 tmax=$dt2_ramp_up time=t/$dt2_ramp_up \
              timeOffset=$dt2_device+$rf_length*($i+0.5)/$c_light/$rf2_pulse_beta_rel
    # make a ramp from 0 to -1 followed by flattop (infinitely long); sum to 0 in combination
    fieldexpr rfdn$i length=$rf_length width=100 height=100 Ez=-$ez2 tmin=0.0 tmax=$dt2_ramp_dn time=t/$dt2_ramp_dn \
              timeOffset=$dt2_device+$dt2_ramp_up+$dt2_flattop+$rf_length*($i+0.5)/$c_light/$rf2_pulse_beta_rel
    place rfup$i z=$rf_length*($i+0.5)+$zoff2
    place rfdn$i z=$rf_length*($i+0.5)+$zoff2
enddo

# output field map
fieldntuple field file=field t=0.0,1000.0,5.0 z=0,1000,10 format=ascii


# G4BL bug - seems like it either does zntuple or timentuple but not both
if $do_zntuple
    zntuple format=ascii zloop=0:1001:20 referenceParticle=1
else
    do ti 0 1000 10
        timentuple output_t file=output_t format=ascii time=$ti*1 referenceParticle=1
    enddo
endif
```


</details>

* This produced the energy versus time gif shown below 

![energy_v_time_log](https://github.com/user-attachments/assets/670db482-e178-4af4-9f0f-91cbdb093b66)
![energy_v_z_log](https://github.com/user-attachments/assets/8fd926cc-1ca4-47b8-8a0e-3e942db77a5a)



### 1.1 mm as the degrader thickness

<img width="649" height="354" alt="image" src="https://github.com/user-attachments/assets/1d171de2-c4fb-4a08-a070-3a4e55495a8d" />

* Wanted to check how well the python script was able to convert the transmit file and so plotted the energy distributions together 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/610250fe-0a37-4e3a-821e-078780c6892a" />

![energy_v_time_log](https://github.com/user-attachments/assets/206be043-4b8c-4945-8804-3806819eb1be)

## Further moderation after mylar degrader 

## Negative E-field 

* Chose to first aim to slow the mean energy muons ~ 0.7 MeV over 500 mm of negative electric field 
* Wanted to lower this mean to different energies : 40, 30, 20 and 10 keV to see which meant more muons could be captured 
* So electric fields sampled were : -1.32, -1.34, -1.36, -1.38 MV/m 
* Also did -1 MV/m in case the other estimates were too high

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/8d815ae0-1f0b-4abd-9075-08f046256627" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/ab806fb0-4090-48b6-bc69-e47087f3246f" />

* Plotted the number of captured muons - muons with less than 1 keV energy - versus the E-field
* Took it from 800 mm into the cell for each of the E-fields
* Can see that number of captured muons increases as E-field magnitude is increased, this means -1.38 MV/m gives the highest efficiency out of all the cells simulated 
* The energy versus time and z gifs for -1.38 MV/m are shown below
* Can see there are few muons that start to turn around, suggests it would benefit from a timed field so that the low energy muons that are turned around by the opposing field are captured. These muons are highlighted in the plot below by the red circle

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/f9227b70-9539-4dd4-8d9c-e140b2585fb0" />

![energy_v_z_log](https://github.com/user-attachments/assets/07f1dd0d-048b-4f66-9b47-8d4c094373d3)
![energy_v_time_log](https://github.com/user-attachments/assets/4ccd91a3-f14a-44cd-8541-09e2bc6ef7ef)

## Neon 

* First tried the density of a bar of helium at room temperature ~ $1.6 \times 10^{-4} \ g/cm^3$

<img width="861" height="420" alt="image" src="https://github.com/user-attachments/assets/c41e90fd-38f4-4899-93de-2813e1bc66d5" />

* First did 500 mm and wanted to see if can tell from the distribution that needed more or less neon
* This shifted the distribution further left as shown below, with ~ 45 % making it through

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/41ff33be-e9d7-4236-80b0-61ba9848e39a" />
<img width="512" height="523" alt="image" src="https://github.com/user-attachments/assets/693377c5-92af-4693-bcb1-2db8d33ca221" />


* But when put into the frictional cooling cell, not many are captured, this suggests that the low energy muons were stopped by the neon that were previously being captured
* When put into the cell less than 10 make it through


## Pulsed electric fields

<details>

<summary>cooling.g4bl</summary>


```

# The lattice file fires a beam of muons through a cell. First the beam gets
# slowed by a decelerating pulse, which stops the muons. Then the beam gets
# reaccelerated by a second pulse, which picks the muons up and reaccelerates
# them. The aim is that the muons "surf" the second pulse, at about 0.5 % speed of
# light, so that they stay at the frictional cooling velocity.
#
# This is not carefully optimised - feel free to mess with the parameters
#

# Helium density
param density_factor=0.09850939157313293
# physics and administrative parameters
param epsMax=1e-3
param c_light=300 # mm/ns
param beam_filename=beam.txt
param do_zntuple=0
param maxStep=100.0
param maxTimeStep=10.0
param steppingVerbose=1
param epsMax=0.001

# Controls the reacceleration pulse
param rf1_pulse_beta_rel=0.00490544908709229 # speed at which the rf pulse moves along device [fraction of c_light]
param dt1_device=10 # ns, time before rf starts switching on
param dt1_ramp_up=10 # ns, time for ramp up of each rf cell
param dt1_flattop=1000 # ns. flat top time for each rf cell
param dt1_ramp_dn=10 # ns, time for ramp down of each rf cell
param ez1=0.024 # MV/m
param zoff1=0.0 # mm

# Controls the deceleration pulse (at the moment ez set to 0 - i.e. no deceleration)
param rf2_pulse_beta_rel=10.0 # speed at which the rf pulse moves along device [fraction of c_light]
param dt2_device=0.0 # ns, time before rf starts switching on
param dt2_ramp_up=10 # ns, time for ramp up of each rf cell
param dt2_flattop=20.0 # ns. flat top time for each rf cell
param dt2_ramp_dn=10 # ns, time for ramp down of each rf cell
param ez2=-1.38 # MV/m
param zoff2=0.0 # mm

# Cell parameters
param full_length=1000 # mm, length of the entire device
param rf_length=10 # mm, length of an individual rf cell
param n_cells=100
param n_cell_decel=50
param n_events=1000

physics muCool disable=Decay # Muon decays are switched off
trackcuts steppingVerbose=$steppingVerbose keep=mu+ maxTime=2000.0

reference particle=mu+ beamZ=0.0 referenceMomentum=1.0

# helium volume - note there is no beam pipe (muons can wander off in radial
# direction, not realistic!)
material He Z=2 A=4.0026 density=8.3E-7 state=g
tube helium_volume outerRadius=100 length=1000 material=He
beam ascii filename=$beam_filename beamZ=-10
fieldexpr bz length=1000 width=100 height=100 Bz=2.0

tube beam_stop outerRadius=1000 length=99.999 material=Be kill=1

place helium_volume z=500
place beam_stop z=1050
place bz z=500


# the reacceleration pulse
do i 0 $n_cells
    # make a ramp from 0 to +1 followed by flattop (infinitely long)
    fieldexpr rfup$i length=$rf_length width=100 height=100 Ez=+$ez1 tmin=0.0 tmax=$dt1_ramp_up time=t/$dt1_ramp_up \
              timeOffset=$dt1_device+$rf_length*($i+0.5)/$c_light/$rf1_pulse_beta_rel
    # make a ramp from 0 to -1 followed by flattop (infinitely long); sum to 0 in combination
    fieldexpr rfdn$i length=$rf_length width=100 height=100 Ez=-$ez1 tmin=0.0 tmax=$dt1_ramp_dn time=t/$dt1_ramp_dn \
              timeOffset=$dt1_device+$dt1_ramp_up+$dt1_flattop+$rf_length*($i+0.5)/$c_light/$rf1_pulse_beta_rel
    place rfup$i z=$rf_length*($i+0.5)+$zoff1
    place rfdn$i z=$rf_length*($i+0.5)+$zoff1
enddo

# the deceleration pulse
do i 0 $n_cell_decel
    # make a ramp from 0 to +1 followed by flattop (infinitely long)
    fieldexpr rfup$i length=$rf_length width=100 height=100 Ez=+$ez2 tmin=0.0 tmax=$dt2_ramp_up time=t/$dt2_ramp_up \
              timeOffset=$dt2_device+$rf_length*($i+0.5)/$c_light/$rf2_pulse_beta_rel
    # make a ramp from 0 to -1 followed by flattop (infinitely long); sum to 0 in combination
    fieldexpr rfdn$i length=$rf_length width=100 height=100 Ez=-$ez2 tmin=0.0 tmax=$dt2_ramp_dn time=t/$dt2_ramp_dn \
              timeOffset=$dt2_device+$dt2_ramp_up+$dt2_flattop+$rf_length*($i+0.5)/$c_light/$rf2_pulse_beta_rel
    place rfup$i z=$rf_length*($i+0.5)+$zoff2
    place rfdn$i z=$rf_length*($i+0.5)+$zoff2
enddo

# output field map
fieldntuple field file=field t=0.0,1000.0,5.0 z=0,1000,10 format=ascii


# G4BL bug - seems like it either does zntuple or timentuple but not both
if $do_zntuple
    zntuple format=ascii zloop=0:1001:20 referenceParticle=1
else
    do ti 0 1000 10
        timentuple output_t file=output_t format=ascii time=$ti*1 referenceParticle=1
    enddo
endif




```


</details>


* Using Chris' input file for pulsed fields tried to implement the same E-fields used in the dc scheme that produced an efficiency ~ 1 % 
* Used -1.38 MV/m because as shown in the figure above for different E-fields this captured the most muons 
* This produced a cell that had an efficiency of ~ 7 % 
* Can see that the timings the fields are not optimised because there are still some that turn around and don't come back. Also takes a long time for the bunches of low energy muons to meet together suggests the field is too low and the timing is off. 


![energy_v_z_log](https://github.com/user-attachments/assets/86968f47-f87f-4659-b7b4-e385a67d53a6)
![energy_v_time_log](https://github.com/user-attachments/assets/5ed8669f-e6dc-4aac-b8a2-8981e68870a7)


