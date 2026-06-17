# Pulsed E-fields 

Below shows the modified Paschen curve for pulsed fields taken from [12]. From this the highest voltage shown is 40 kV for 900 Torr cm, so for a few microseconds a voltage of 20 kV seems appropriate. 

<img width="500" height="412" alt="image" src="https://github.com/user-attachments/assets/d3a4451c-e0bc-438d-9c35-9bd2cddbea0f" />


## How the pulsed fields are implemented in cooling.g4bl input file 

* This is Chris' input file which has has only the values changed 
* Below shows how the reacceleration pulse is controlled with the ramp up and down parameters, and how long it is flat top for 

```
# Controls the reacceleration pulse
param rf1_pulse_beta_rel=0.00490544908709229 # speed at which the rf pulse moves along device [fraction of c_light]
param dt1_device=10 # ns, time before rf starts switching on
param dt1_ramp_up=10 # ns, time for ramp up of each rf cell
param dt1_flattop=1000 # ns. flat top time for each rf cell
param dt1_ramp_dn=10 # ns, time for ramp down of each rf cell
param ez1=0.00875 # MV/m
param zoff1=0.0 # mm
```

* This controls the deceleration pulse 

```
# Controls the deceleration pulse (at the moment ez set to 0 - i.e. no deceleration)
param rf2_pulse_beta_rel=10.0 # speed at which the rf pulse moves along device [fraction of c_light]
param dt2_device=0.0 # ns, time before rf starts switching on
param dt2_ramp_up=10 # ns, time for ramp up of each rf cell
param dt2_flattop=20.0 # ns. flat top time for each rf cell
param dt2_ramp_dn=10 # ns, time for ramp down of each rf cell
param ez2=-0.0175 # MV/m
param zoff2=0.0 # mm
```
* The distance over which the fields act is controlled by the cell parameters below 
* The number of cells show that the forward field acts over the whole cell and the negative field acts over half

```
param -unset cell_radius=40
param -unset cell_length=400

param full_length=$cell_length # mm, length of the entire device
param rf_length=10 # mm, length of an individual rf cell
param n_cells=40
param n_cell_decel=20
param n_events=1000
```

* The cells are then implemented using the do loop shown below 

```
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
``` 

## 7 % scheme 

* When writing my report thought that the negative electric field was on for 130 ns but realised misunderstood what was done, in the DC scheme a lot turned around after 130 ns of the negative field and so wanted to make sure it wasn't on that long, and this time illustrated well that the field was turning a lot of low energy muons around
* The parameters used for the ramping up and down and flat top are shown below 

```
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
```

<img width="822" height="695" alt="image" src="https://github.com/user-attachments/assets/f7668479-95e8-4dae-806f-5fc05d9ded37" />

* In fact for the 7 % scheme the negative voltage ramps up in 10 ns, is flat top for nearly 20 ns and ramps down in another 10 ns. The voltage turns positive after 40 ns which also ramps up in 10 ns, it is flattop for 1000 ns 

This is shown at z = 0 mm below 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/2bd79ec0-ab48-4197-a722-4b0e6fea9667" />

## Changing how the fields switch 

### 1000 ns flat top with 10 ns ramp up 

* Shows the start of the cell at 0 mm and end of the cell at 400 mm 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/a0d97af3-b555-43cc-ad85-dceec32a597d" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/e231c777-033a-4876-8dbf-240882ea7b99" />

## Beam file 

* The energy distribution shown below was for a surface energy muon beam with 2 % put through 1 mm mylar, using TRIM file put into TRIM 
* The maximum field the pulse slicer has is -40 to 40 kV in 10 ns 
* 
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/ea3c734e-f453-48a2-a1bc-b1d9ba4ffe09" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/c43a49ae-9461-4403-b042-d53f5df08c0c" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/eab358ff-0e93-4277-9a6b-7b94dc59b8f3" />


## Pulse slicer parameters 

* Want to have it so the electric field flat tops for 1000 ns for the positive field and then see how changing the flat top of the negative field changes the efficiency



