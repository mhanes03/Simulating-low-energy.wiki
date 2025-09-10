# Running cooling.g4bl 
Before introducing an electric field in the gas cell will investigate the cooling cell produced by the input file cooling.g4bl shown below. This input file takes the muons and has them decelerated by an rf pulse to stop the muons and then a reacceleration pulse to get the muons to approximately 0.5 % speed of light. 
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


The aim was to reproduce the plots shown in the gif below, but when plotting the z slices there were muons that appeared to be stuck at approximately zero energy which didn't seem to present when comparing to the outputs shown below. 

![animation_plane_kinetic_energy](https://github.com/user-attachments/assets/26f03c6d-539b-417e-8ceb-744087ca65ef)

### Run One 
Ran the input file above, cooling.g4bl, and when plotting the kinetic energy versus time as a function of the z position this produced the figure shown below. 
<img width="655" height="420" alt="image" src="https://github.com/user-attachments/assets/e5a39498-dbf4-4631-ad7a-1b34089985ad" /> 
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
Plotted the energy distribution as shown below, and as indicated above there seem to be some muons with very low energy, 
<details>
<summary></summary>


```

```


</details>

<img width="559" height="405" alt="image" src="https://github.com/user-attachments/assets/1b9918eb-db79-4f87-b209-92b97e54b5f6" />

<img width="640" height="480" alt="t_vs_kinetic_energy_0050" src="https://github.com/user-attachments/assets/3db03ab8-2b7e-4916-a43b-65fa20560f13" />

### Run two
Turned on muCool physics list to see how this changed the outputs, below shows the energy versus time as a function of z, with z = 1000 mm being at the end of the cell. The plot on the right is the energy versus time for the whole simulation, this data came from the timentuple whereas the z slice plots get their data from the zntuples. These seem to still show stragglers at low energy, but also now include much higher energy muons. 

<img width="550" height="375" alt="run_three_energy_v_time" src="https://github.com/user-attachments/assets/d0f82a85-df36-4b57-8b5e-c3a17d491f87" />

<img width="553" height="382" alt="run_three_energy_versus_time_ttuple" src="https://github.com/user-attachments/assets/adb9d4d2-5d35-4a88-8318-e478ab68f733" />

### Run three
Ran the same as above but turned decay on to see if this would remove the high energy muons  
<img width="550" height="375" alt="run_four_energy_v_time" src="https://github.com/user-attachments/assets/cd3a50c6-9dcc-4912-9d5c-70133829b8b7" />

<img width="518" height="363" alt="run_four_energy_versus_Time_ttuple" src="https://github.com/user-attachments/assets/fadf0163-3aa4-456c-b3b6-dcc48fc12414" />
