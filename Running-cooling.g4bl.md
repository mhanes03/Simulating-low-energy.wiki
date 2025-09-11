# Running cooling.g4bl 
https://github.com/mhanes03/Simulating-low-energy/tree/main/run_cooling_g4bl

Before introducing an electric field in the gas cell that was described in the optimising the cell page will investigate the cooling cell produced by the input file cooling.g4bl shown below. This input file takes the muons and has them decelerated by an rf pulse to stop the muons and then a reacceleration pulse to get the muons to approximately 0.5 % speed of light. This input file initially uses the physics list QGSP_BIC. 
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
param density_factor=0.005
# physics and administrative parameters
param epsMax=1e-3
param c_light=300 # mm/ns
param beam_filename=beam.bltrk
param do_zntuple=1

# Controls the reacceleration pulse
param rf1_pulse_beta_rel=0.005 # speed at which the rf pulse moves along device [fraction of c_light]
param dt1_device=100.0 # ns, time before rf starts switching on
param dt1_ramp_up=10 # ns, time for ramp up of each rf cell
param dt1_flattop=10 # ns. flat top time for each rf cell
param dt1_ramp_dn=10 # ns, time for ramp down of each rf cell
param ez1=1.0 # MV/m

# Controls the deceleration pulse (at the moment ez set to 0 - i.e. no deceleration)
param rf2_pulse_beta_rel=0.2 # speed at which the rf pulse moves along device [fraction of c_light]
param dt2_device=50.0 # ns, time before rf starts switching on
param dt2_ramp_up=10 # ns, time for ramp up of each rf cell
param dt2_flattop=10 # ns. flat top time for each rf cell
param dt2_ramp_dn=10 # ns, time for ramp down of each rf cell
param ez2=-0.0 # MV/m

# Cell parameters
param full_length=1000 # mm, length of the entire device
param rf_length=10 # mm, length of an individual rf cell
param n_cells=100
param n_events=1000

physics QGSP_BIC disable=Decay # Muon decays are switched off
trackcuts steppingVerbose=1

reference particle=mu+ beamZ=0.0 referenceMomentum=1.0

# helium volume - note there is no beam pipe (muons can wander off in radial
# direction, not realistic!)
material tubeHe Z=2 A=4.0026 density=1.663e-04*$density_factor
tube atube outerRadius=100 length=1000 material=tubeHe
beam ascii filename=$beam_filename nEvents=$n_events
fieldexpr bz length=1000 width=100 height=100 Bz=2.0

place atube z=500
place bz z=500


# the reacceleration pulse
do i 0 $n_cells
    # make a ramp from 0 to +1 followed by flattop (infinitely long)
    fieldexpr rfup$i length=$rf_length width=100 height=100 Ez=+$ez1 tmin=0.0 tmax=$dt1_ramp_up time=t/$dt1_ramp_up \
              timeOffset=$dt1_device+$rf_length*($i+0.5)/$c_light/$rf1_pulse_beta_rel
    # make a ramp from 0 to -1 followed by flattop (infinitely long); sum to 0 in combination
    fieldexpr rfdn$i length=$rf_length width=100 height=100 Ez=-$ez1 tmin=0.0 tmax=$dt1_ramp_dn time=t/$dt1_ramp_dn \
              timeOffset=$dt1_device+$dt1_ramp_up+$dt1_flattop+$rf_length*($i+0.5)/$c_light/$rf1_pulse_beta_rel
    place rfup$i z=$rf_length*($i+0.5)
    place rfdn$i z=$rf_length*($i+0.5)
enddo

# the deceleration pulse
do i 0 $n_cells
    # make a ramp from 0 to +1 followed by flattop (infinitely long)
    fieldexpr rfup$i length=$rf_length width=100 height=100 Ez=+$ez2 tmin=0.0 tmax=$dt2_ramp_up time=t/$dt2_ramp_up \
              timeOffset=$dt2_device+$rf_length*($i+0.5)/$c_light/$rf2_pulse_beta_rel
    # make a ramp from 0 to -1 followed by flattop (infinitely long); sum to 0 in combination
    fieldexpr rfdn$i length=$rf_length width=100 height=100 Ez=-$ez2 tmin=0.0 tmax=$dt2_ramp_dn time=t/$dt2_ramp_dn \
              timeOffset=$dt2_device+$dt2_ramp_up+$dt2_flattop+$rf_length*($i+0.5)/$c_light/$rf2_pulse_beta_rel
    place rfup$i z=$rf_length*($i+0.5)
    place rfdn$i z=$rf_length*($i+0.5)
enddo

# output field map
fieldntuple field file=field t=0.0,1000.0,5.0 z=0,1000,10
# G4BL bug - seems like it either does zntuple or timentuple but not both
if $do_zntuple
    zntuple output_z file=output_z format=ascii zloop=0:1000:20 referenceParticle=1
else
    do ti 0 1000
        timentuple output_t file=output_t format=ascii time=$ti*1 referenceParticle=1
    enddo
endif

```

</details>


The aim was to reproduce the plots shown in the gif below, but when plotting the z slices there were muons that appeared to be stuck at approximately zero energy which didn't seem to be present when comparing to the outputs shown below. 

![animation_plane_kinetic_energy](https://github.com/user-attachments/assets/26f03c6d-539b-417e-8ceb-744087ca65ef)

## Run one and two
Initially ran the input file cooling.g4bl with no changes for run one. Then run two ran it again to have the zntuple positions outputted separately, by changing the zntuple line to what is shown below.

```
zntuple format=ascii zloop=0:1000:20 referenceParticle=1
```

These outputs produced the plots shown below. The first plot shows the energy versus time for a z slice of the cell, for this plot it was the end of the cell, z = 1000 mm, and the second plot shows the energy distribution for the same position. The energy versus time plot was done in gnuplot using the gpl script energy_v_time.gpl shown below. The energy distribution was produced using gnuplot using 

The other z positions were plotted and are shown in the run_cooling_g4bl folder in each of the runs, using the z = 1000 mm here for comparison to check that can get the same output. 

<details>
<summary>energy_v_time.gpl</summary>


```
# Load styles
load "~/nature.journal"
load "~/bluegold-sl.colour"

set term pdfcairo
set key top left

# Set axis labels
set ylabel "Kinetic energy (MeV)"
set xlabel "Time (ns)"

set output 'energy_v_time.pdf'

p 'output_t.txt' u 7:((($4)**2+($5)**2+($6)**2)/(2*105.66)) w p notitle

cd 'zntuples'
start = 0
end = 1000
step = 20

# Set axis labels
set ylabel "Kinetic energy (MeV)"
set xlabel "Time (ns)"

# using autoscale
files(n) = sprintf('Z%d.txt', n)
do for [i=start:end:step] {set output sprintf('%d.pdf', i) 

p[][] files(i) u 7:((($4)**2+($5)**2+($6)**2)/(2*105.66)) w p title sprintf('z = %d mm', i)
}

```


</details> 

<details>
<summary>energy_distr.gpl</summary>


```
# Load styles
load "~/nature.journal"
load "~/bluegold-sl.colour"

cd 'zntuples' 

start = 0
end = 1000
step = 20

set term pdfcairo
set autoscale
set key top right

# Set axis labels
set xlabel "Energy (MeV)"
set ylabel "Events"

set style fill solid 0.5 

# using autoscale
files(n) = sprintf('Z%d.txt', n)
do for [i=start:end:step] {set output sprintf('%d.pdf', i) 
p files(i) u ((($4)**2+($5)**2+($6)**2)/(2*105.66)) bins=20 w boxes title sprintf('z = %d mm', i)}
```


</details>
When comparing the two plots to that seen in the frame from the gif for z = 1000 mm, shown below, there are some low energy muons that are in the plot. The energy distribution has a large number of the muons close to zero as the bar is much bigger than those at higher energies. This is seen in the energy versus time plot too with a few points at close to zero energy at before 100 ns. This suggests there may be some low energy muons which were not expected. 
<img width="655" height="420" alt="image" src="https://github.com/user-attachments/assets/e5a39498-dbf4-4631-ad7a-1b34089985ad" /> 

<img width="559" height="405" alt="image" src="https://github.com/user-attachments/assets/1b9918eb-db79-4f87-b209-92b97e54b5f6" />

<img width="640" height="480" alt="t_vs_kinetic_energy_0050" src="https://github.com/user-attachments/assets/3db03ab8-2b7e-4916-a43b-65fa20560f13" />

## Run three
Turned on muCool physics list to see how this changed the outputs, below shows the energy versus time as a function of z, with z = 1000 mm being at the end of the cell. The first plot shows the energy versus time plot, and unlike the plot from run two there are some much higher energy muons, getting to 12 MeV, and there still appears to be the low energy ones before 100 ns. This was not was expected, wasn't sure if decay being turned on was causing this and so the next run decay was turned off. These high energy muon were seen in the energy versus time plot not a function of z, with some muons reaching 15 MeV, which was not expected by the rf pulse. 

<img width="550" height="375" alt="run_three_energy_v_time" src="https://github.com/user-attachments/assets/d0f82a85-df36-4b57-8b5e-c3a17d491f87" />

<img width="553" height="382" alt="run_three_energy_versus_time_ttuple" src="https://github.com/user-attachments/assets/adb9d4d2-5d35-4a88-8318-e478ab68f733" />

## Run four
Ran the same as above but turned decay on to see if this would remove the high energy muons, and as seen in the plots below it seems to have removed the high energy muons. Not sure why this removed them, or how they reached such high energy. However, these plots still have the low energy muons before 100 ns and so suggests that it is not something to do with the physics list. 

<img width="530" height="375" alt="run_four_energy_v_time" src="https://github.com/user-attachments/assets/cd3a50c6-9dcc-4912-9d5c-70133829b8b7" />

<img width="518" height="363" alt="run_four_energy_versus_Time_ttuple" src="https://github.com/user-attachments/assets/fadf0163-3aa4-456c-b3b6-dcc48fc12414" />


## Run five 
Found out that the input file shown above tracks all the particles, and so in the plots previously they included electrons as well as the muons, and so the stragglers shown in the plots were not low energy muons but instead were electrons. And after changing the line as shown below to only keep the muons tracked. The plots now looked more like what was expected. 
```
trackcuts steppingVerbose=1

trackcuts keep=mu+ steppingVerbose=1
```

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
param density_factor=0.005
# physics and administrative parameters
param epsMax=1e-3
param c_light=300 # mm/ns
param beam_filename=beam.bltrk
param do_zntuple=0

# Controls the reacceleration pulse
param rf1_pulse_beta_rel=0.005 # speed at which the rf pulse moves along device [fraction of c_light]
param dt1_device=100.0 # ns, time before rf starts switching on
param dt1_ramp_up=10 # ns, time for ramp up of each rf cell
param dt1_flattop=10 # ns. flat top time for each rf cell
param dt1_ramp_dn=10 # ns, time for ramp down of each rf cell
param ez1=1.0 # MV/m

# Controls the deceleration pulse (at the moment ez set to 0 - i.e. no deceleration)
param rf2_pulse_beta_rel=0.2 # speed at which the rf pulse moves along device [fraction of c_light]
param dt2_device=50.0 # ns, time before rf starts switching on
param dt2_ramp_up=10 # ns, time for ramp up of each rf cell
param dt2_flattop=10 # ns. flat top time for each rf cell
param dt2_ramp_dn=10 # ns, time for ramp down of each rf cell
param ez2=-0.0 # MV/m

# Cell parameters
param full_length=1000 # mm, length of the entire device
param rf_length=10 # mm, length of an individual rf cell
param n_cells=100
param n_events=1000

physics QGSP_BIC disable=Decay # Muon decays are switched off
trackcuts keep=mu+ steppingVerbose=1

reference particle=mu+ beamZ=0.0 referenceMomentum=1.0

# helium volume - note there is no beam pipe (muons can wander off in radial
# direction, not realistic!)
material tubeHe Z=2 A=4.0026 density=1.663e-04*$density_factor
tube atube outerRadius=100 length=1000 material=tubeHe
beam ascii filename=$beam_filename nEvents=$n_events
fieldexpr bz length=1000 width=100 height=100 Bz=2.0

place atube z=500
place bz z=500


# the reacceleration pulse
do i 0 $n_cells
    # make a ramp from 0 to +1 followed by flattop (infinitely long)
    fieldexpr rfup$i length=$rf_length width=100 height=100 Ez=+$ez1 tmin=0.0 tmax=$dt1_ramp_up time=t/$dt1_ramp_up \
              timeOffset=$dt1_device+$rf_length*($i+0.5)/$c_light/$rf1_pulse_beta_rel
    # make a ramp from 0 to -1 followed by flattop (infinitely long); sum to 0 in combination
    fieldexpr rfdn$i length=$rf_length width=100 height=100 Ez=-$ez1 tmin=0.0 tmax=$dt1_ramp_dn time=t/$dt1_ramp_dn \
              timeOffset=$dt1_device+$dt1_ramp_up+$dt1_flattop+$rf_length*($i+0.5)/$c_light/$rf1_pulse_beta_rel
    place rfup$i z=$rf_length*($i+0.5)
    place rfdn$i z=$rf_length*($i+0.5)
enddo

# the deceleration pulse
do i 0 $n_cells
    # make a ramp from 0 to +1 followed by flattop (infinitely long)
    fieldexpr rfup$i length=$rf_length width=100 height=100 Ez=+$ez2 tmin=0.0 tmax=$dt2_ramp_up time=t/$dt2_ramp_up \
              timeOffset=$dt2_device+$rf_length*($i+0.5)/$c_light/$rf2_pulse_beta_rel
    # make a ramp from 0 to -1 followed by flattop (infinitely long); sum to 0 in combination
    fieldexpr rfdn$i length=$rf_length width=100 height=100 Ez=-$ez2 tmin=0.0 tmax=$dt2_ramp_dn time=t/$dt2_ramp_dn \
              timeOffset=$dt2_device+$dt2_ramp_up+$dt2_flattop+$rf_length*($i+0.5)/$c_light/$rf2_pulse_beta_rel
    place rfup$i z=$rf_length*($i+0.5)
    place rfdn$i z=$rf_length*($i+0.5)
enddo

# output field map
fieldntuple field file=field t=0.0,1000.0,5.0 z=0,1000,10
# G4BL bug - seems like it either does zntuple or timentuple but not both
if $do_zntuple
    zntuple format=ascii zloop=0:1000:20 referenceParticle=1
else
    do ti 0 1000
        timentuple output_t file=output_t format=ascii time=$ti*1 referenceParticle=1
    enddo
endif
```


</details>

Below shows the energy versus time plots, the first being the plot as a function of z, with data from zntuple, and the second plot is the energy versus time from the timentuple data. The energy versus time as a function of z now matches what was seen in the gif and so suggests that the input file is behaving as would be expected.

<img width="636" height="444" alt="run_five_energy_v_time" src="https://github.com/user-attachments/assets/04194419-d124-4c07-96de-8eea8fdacfda" />

<img width="653" height="435" alt="run_five_energy_versus_time_ttuple" src="https://github.com/user-attachments/assets/cdd83a5f-e625-491c-a5d3-61178488f754" />

## Run six
Is the same as run five but was run using the muCool physics list, the energy versus time plot as a function of z plot looks very similar expect there are muons that are arriving to z = 1000 mm much later than the majority of muons. 

<img width="646" height="435" alt="run_six_energy_versus_time" src="https://github.com/user-attachments/assets/6508a384-1dde-48d1-a78d-de59da7147b9" />

<img width="647" height="437" alt="energy_v_time_ttuple" src="https://github.com/user-attachments/assets/77ef103a-ccc0-43ff-aa67-b7947fecc8ca" />

## Making gifs 
Made some gifs for when using QGSP_BIC physics list and muCool to be able to see how enegry versus time changes as a function of z properly using the gpl script shown below, energy_v_time_gif.gpl. 

<details>
<summary>energy_v_time_gif.gpl</summary>


```
# Load styles
load "~/nature.journal"
load "~/bluegold-sl.colour"

set term gif animate delay 50 loop 0 
set key top right

set output 'energy_v_time_3000.gif'

cd 'zntuples'

start = 0
end = 1000
step = 20

# Set axis labels
set ylabel "Kinetic energy (MeV)"
set xlabel "Time (ns)"

# using autoscale
files(n) = sprintf('Z%d.txt', n)

# with scales defined 
do for [i=start:end:step] {p[0:190][0:1.1] files(i) u 7:((($4)**2+($5)**2+($6)**2)/(2*105.66)) w p title sprintf('z = %d mm', i)}

exit 
```


</details>

### QGSP_BIC 

Below shows the gif when using the QGSP_BIC physics, this seems to match the same shape as the gif shown at the top of the page 


![energy_v_time](https://github.com/user-attachments/assets/b58e140c-6bc2-4624-b628-569dec4af6a7)

### muCool 
Below shows the gif when using the muCool physics list and so this includes the low energy physics processes. The only difference between the gifs is the scale of the time axis, because there are some muons that appear at 3000 ns for larger z values, and so this was done to accommodate for those, but it is easier to see what is happening when the scale is smaller and so both were done.

![energy_v_time_1000](https://github.com/user-attachments/assets/03605149-006c-4558-9466-2719adea85f3)

![energy_v_time_3000](https://github.com/user-attachments/assets/6ab3e2b2-a059-443f-b434-4afd9029bca8)