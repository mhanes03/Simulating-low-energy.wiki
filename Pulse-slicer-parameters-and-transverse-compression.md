## Pulse slicer and transverse compression 

For the beam file added a realistic x and y sigma so that can see the compression of the beam spot, this was done by adding the distribution to the python script shown in the snippet below.

```python
mean_x = 0 
mean_y = 0 

sigma = 5

x = np.random.normal(mean_x, sigma, samples)
y = np.random.normal(mean_y, sigma, samples)
```

<details>

<summary>convert_to_BLTrack_x_y_distr.py</summary>

```python
import numpy as np 

# for the gaussian distribution for time, in ns 
mean = 100
sigma = 0.02*100

# rest mass of muon 
m = 105.66

# g4 variables 
PDGID = -13 
TRACKID = 0
Parent = 0 
weight = 1

file = 'new_TRANSMIT.txt'

ion_num,atomic_num,E_k,x,y,z,cosine_x,cosine_y,cosine_z= np.loadtxt(file, unpack=True, skiprows=12)

# length of the file to determine number of samples 
samples = len(x)
time = np.random.normal(mean, sigma, samples)

# convert units 

# Angstrom to mm 
x = x*1E-7
y = y*1E-7
z = z*1E-7

mean_x = 0 
sigma = 5

mean_y = 0 

x = np.random.normal(mean_x, sigma, samples)
y = np.random.normal(mean_y, sigma, samples)

# eV to MeV
E_k = E_k*1E-6

with open('beam.txt', 'a') as f:
		f.write('#x' + ' ' + 'y' + ' ' + 'z' + ' ' + 'Px' + ' ' + 'Py' + ' ' + 'Pz' + ' ' + 't' +  ' ' + 'PDGid' + ' ' + 'EventNum' + ' ' + 'TRACKID' + ' ' + 'Parent' + ' ' + 'Weight' + '\r\n')

f.close()

for i in range(1, samples, 1):

	with open('beam.txt', 'a') as f:
		f.write(str(x[i]) + ' ' + str(y[i]) + ' ' + str(x[i]) + ' ' + str((np.sqrt((m+E_k[i])**2 - m**2))*cosine_z[i]) + ' ' + str((np.sqrt((m+E_k[i])**2 - m**2))*cosine_y[i]) + ' ' + str((np.sqrt((m+E_k[i])**2 - m**2))*cosine_x[i]) + ' ' + str(0) +  ' ' + str(PDGID) + ' ' + str(i) + ' ' + str(TRACKID) + ' ' + str(Parent)+ ' ' + str(weight) + '\r\n')

f.close()

```


</details>

## Beam file contour plots and surface plots 

Below shows the 2D Gaussians for the beam files from the TRIM data, first shows the realistic beam spread for 5 mm sigma and then an even larger beam spot with 10 mm sigma. This was to check how effective the compression was. 

### $\sigma_{x,y} =$ 5 mm 

<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/5e0b4f09-ff57-46f1-b4b4-5ed147aaafae" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/b4b59385-2728-4dfd-9aec-6f86aa4385a9" />

### $\sigma_{x,y} =$ 10 mm 

<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/58a10296-7af0-4afa-a471-9f3a92a3fbdf" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/2d6a7096-8144-4967-8be8-6499bbe50556" />

### 2D Gaussians 

The function below prepares the x and y arrays from the data file so that they can be used to plot the 2D Gaussian distributions in either a contour, surface plot. The functions written below were developed from the website [link](https://medium.com/data-science/simple-example-of-2d-density-plots-in-python-83b83b934f67). 

```python 
def prepare_for_2D_gaussian(x, y):
    import numpy as np 
    import matplotlib.pyplot as plt
    import scipy.stats as st
    
    # Define the borders
    deltaX = (max(x) - min(x))/10
    deltaY = (max(y) - min(y))/10
    xmin = min(x) - deltaX
    xmax = max(x) + deltaX
    ymin = min(y) - deltaY
    ymax = max(y) + deltaY
    print(xmin, xmax, ymin, ymax)
    # Create meshgrid
    xx, yy = np.mgrid[xmin:xmax:100j, ymin:ymax:100j]
    positions = np.vstack([xx.ravel(), yy.ravel()])
    values = np.vstack([x, y])
    kernel = st.gaussian_kde(values)
    f = np.reshape(kernel(positions).T, xx.shape)
    return xx, yy, f, xmin, xmax, ymin, ymax

```

The function below plots the surface plot for the 2D Gaussian plot 

```python
def twod_gaussian_surface_plot(xx, yy, f, xlabel, ylabel, color_map, title, angle_one, angle_two):
    import matplotlib.pyplot as plt
    from matplotlib import colormaps
    fig = plt.figure(figsize=(13, 7))
    ax = plt.axes(projection='3d')
    surf = ax.plot_surface(xx, yy, f, rstride=1, cstride=1, cmap=color_map, edgecolor='none')
    ax.set_xlabel(xlabel)
    ax.set_ylabel(ylabel)
    ax.set_zlabel('Counts')
    ax.set_title(title)
    fig.colorbar(surf, shrink=0.5, aspect=5) # add color bar indicating the PDF
    ax.view_init(angle_one, angle_two)
```

The function below plots the contour plot for the 2D Gaussian 
```python
def countour_2dgaussian(xmin, xmax, ymin, ymax, xx, yy, f, colour_map, xlabel, ylabel, title):
    import matplotlib.pyplot as plt
    from matplotlib import colormaps
    fig = plt.figure(figsize=(8,8))
    ax = fig.gca()
    ax.set_xlim(xmin, xmax)
    ax.set_ylim(ymin, ymax)
    cfset = ax.contourf(xx, yy, f, cmap=colour_map)
    ax.imshow(np.rot90(f), cmap=colour_map, extent=[xmin, xmax, ymin, ymax])
    cset = ax.contour(xx, yy, f, colors='k')
    ax.clabel(cset, inline=1, fontsize=10)
    ax.set_xlabel(xlabel)
    ax.set_ylabel(ylabel)
    plt.title(title)

```

The function below plots the surface plot for the 2D Gaussian plot with a wireframe 

```python 
def wireframe(xx, yy, f, xlabel, ylabel, zlabel, title, colour):
    import matplotlib.pyplot as plt
    fig = plt.figure(figsize=(13, 7))
    ax = plt.axes(projection='3d')
    w = ax.plot_wireframe(xx, yy, f, color=colour)
    ax.set_xlabel(xlabel)
    ax.set_ylabel(ylabel)
    ax.set_zlabel(zlabel)
    ax.set_title(title);

```
## Er = -0.1 MV/m Ez = 0.04 MV/m (0.04 MV) $\sigma_{x,y} =$ 10 mm

Below shows the result for the larger sigma value

### Efficiency


<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/74c1f655-9068-447f-a7be-11fffe2f34cb" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/d0aa7a39-d328-416a-9567-e14318d7da8d" />

## Beam spot at z = 100 mm 

<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/c4c896c6-dc51-42b3-a3d3-2900b0b25657" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/5ccc541a-4184-4ef6-a8df-123847330371" />

## 2D Gaussians from tntuples

Chose to look at the beam spots greater than 50 ns because after this time only the low energy muons were still in the cell, and so this will be the beam spot of the low energy muons. From these gaussians can see that the beam spot squishes to between -1 and 1 mm by 1500 ns. 

<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/13830729-7dcf-43b9-93a0-6043225ded2a" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/92462d51-be06-4ccb-81d3-599f7db3aae1" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/bd4497a8-0410-468d-b228-c3571f2cd4fe" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/78bf0b0e-c7d5-4ce5-8b13-737a0e7c1f62" />

## Gifs 

Can see from the gifs that the z spread of the low energy muons is over the whole cell, and that there are a few muons that has a very low energy ~ 0.01 eV and they do not move once reaching this energy. 

<img width="373" height="263" alt="energy_v_z_log" src="https://github.com/user-attachments/assets/1a1592e9-869c-43b6-9a90-6cc74bd5339e" />
<img width="373" height="263" alt="energy_v_time_log" src="https://github.com/user-attachments/assets/23fb0ab8-0f79-46dc-bd14-1fc11f3ac856" />


## Er = -0.1 MV/m Ez = 0.04 MV/m (0.04 MV) $\sigma_{x,y} =$ 5 mm

## 1000 mm long cell 

For this cell the negative field was over half the cell and the positive field was over the whole cell, and for the smaller sigma value of 5 mm. 

<details>

<summary>input.g4bl</summary>

```
physics muCool disable=Decay # Muon decays are switched off
trackcuts keep=mu+ maxTime=1e+9

param epsMax=0.001

param -unset cell_length=1000 cell_radius=40
param -unset ez_pos=0.04
param -unset ez_neg=0.08

param -unset ramp_up=10
param -unset neg_flatop=10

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

param -unset E_field_magnitude=0.1

fieldexpr negative_field length=$cell_length/2 radius=$cell_radius Ez=-$ez_neg time=t/$ramp_up tmin=0 tmax=$ramp_up timeOffset=0

fieldexpr pos_field length=$cell_length/2 radius=$cell_radius Ez=$ez_pos time=t/$ramp_up tmin=0 tmax=3*$ramp_up timeOffset=$neg_flatop

fieldexpr pos_field_two length=$cell_length/2 radius=$cell_radius Ez=$ez_pos time=t tmin=0 tmax=1 timeOffset=$neg_flatop

fieldexpr E_transverse length=$cell_length radius=$cell_radius Er=-$E_field_magnitude


place negative_field z=10+$cell_length/4
place pos_field z=10+$cell_length/4
place E_transverse z=10+$cell_length/2
place pos_field_two z=10+$cell_length/4+$cell_length/2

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

### Efficiency 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/6e4f9959-4182-4a2a-8026-9da909e98701" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/1ca6d13e-5c1b-4afd-9629-338d02ee70e5" />


## 2D Gaussians 

### Beam spot at z = 100 mm 

<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/bf13b559-fc1d-4b1a-931e-d85b8479684d" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/16e6e24e-f3df-4e76-aa80-e9a21807fd45" />


Plotted the x and y 2D gaussian distributions by both contour plots and surface plots, can see that the distribution gets much smaller 
### Contour plot 
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/2014d243-6e6b-4b48-bef1-5c5c00a6346c" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/995e8ffb-ccb0-41b9-aed5-7370e5162a70" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/466099b5-8753-44c6-a8a3-88c5180e44aa" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/5ce93f90-28d9-48ec-a777-ecdc23217976" />

### Surface plot 
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/66885328-46d4-4a0f-a5f7-208b4d784565" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/29c916de-c0ff-4601-8015-962f497a080f" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/bac334a1-ec6d-4b48-9c33-4c934b791097" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/3edb57df-66dd-48b2-8705-04cc783a214b" />

## Gifs 

<img width="373" height="263" alt="energy_v_z_log" src="https://github.com/user-attachments/assets/3151bc53-d43b-47b5-86a4-57d5a64d66a3" />
<img width="373" height="263" alt="energy_v_time_log" src="https://github.com/user-attachments/assets/3a4c2d34-2272-416b-aa66-16a8bea1068c" />

## 500 mm long cell 

This was a negative field (-20 kV) over half the cell and positive (40 kV) over the full 500 mm, this was an attempt to see if the z spread could be reduced because the muons have a shorter distance to travel. Initially can see that the efficiency of the system was less than previous simulations, now ~ 2.5 % instead of ~ 6 %. This may be because the efficiency of the system is very linked to the density of helium used and because the cell is now half the size then there is less helium for the muons to lose energy from. 

<details>

<summary>input.g4bl</summary>


```
physics muCool disable=Decay # Muon decays are switched off
trackcuts keep=mu+ maxTime=1e+9

param epsMax=0.001

param -unset cell_length=500 cell_radius=40
param -unset ez_pos=0.08
param -unset ez_neg=0.08

param -unset ramp_up=10
param -unset neg_flatop=10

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

param -unset E_field_magnitude=0.1

fieldexpr negative_field length=$cell_length/2 radius=$cell_radius Ez=-$ez_neg time=t/$ramp_up tmin=0 tmax=$ramp_up timeOffset=0

fieldexpr pos_field length=$cell_length/2 radius=$cell_radius Ez=$ez_pos time=t/$ramp_up tmin=0 tmax=3*$ramp_up timeOffset=$neg_flatop

fieldexpr pos_field_two length=$cell_length/2 radius=$cell_radius Ez=$ez_pos time=t tmin=0 tmax=1 timeOffset=$neg_flatop

fieldexpr E_transverse length=$cell_length radius=$cell_radius Er=-$E_field_magnitude


place negative_field z=10+$cell_length/4
place pos_field z=10+$cell_length/4
place E_transverse z=10+$cell_length/2
place pos_field_two z=10+$cell_length/4+$cell_length/2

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


### Efficiency 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/71e93d4c-87ab-4425-aa49-21522eae7b60" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/6e63422e-2b0a-4ad1-8456-088e84426a4c" />

## 2D Gaussian plots 

## Beam spot at z = 100 mm 

<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/2a820b32-3228-43b4-9f37-446d45120a43" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/8baaeb74-d1a3-4990-a402-7822ce834b79" />

### Contour plots 

Compared to the contour plots for the set of parameters above, the beam spots did not get as small getting to between -3 and 3 mm instead of less than 1 mm. 

<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/04338b81-edfc-4ca6-b0cc-762eedb6cc9b" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/3226a564-fa20-41eb-9ffe-baeee7a7a028" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/c134ea6d-d638-4fff-b80a-56b87c0e31f6" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/40fac741-88d0-47a2-9bf5-16473c4a725c" />


### Surface plots 

<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/2fd7a9cc-d91f-464e-b75c-ad5b8c4d8e93" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/440ee14d-05e6-491c-b63f-b3cfc01eb9ab" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/9ec62a87-4cc7-40c4-a5e7-2c6ecf212072" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/08a89c67-fe8e-440e-aee4-1b48f0de5c5e" />

## Gifs 
<img width="373" height="263" alt="energy_v_time_log" src="https://github.com/user-attachments/assets/909e8302-be9f-4d6b-9d78-5c8c90cdd5b1" />
<img width="373" height="263" alt="energy_v_z_log" src="https://github.com/user-attachments/assets/e5d7dc23-5ad8-47ef-80af-97714d1703e2" />

## Time distributions

If the system had a cryogenic solid then would need to know the time distribution of these muons when they arrive at the moderator. From the efficiency plot versus z decided to look at the 270 - 300 mm and their time distributions. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/8c4c64cf-5283-43a8-8da3-d49268986ac0" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/16f69d73-b5fa-4d72-bffc-b77965825bc7" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/9158a946-4695-4bce-801b-199123d9963a" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/c44906b1-6102-4702-920b-94a13293d056" />

## Sampling transverse fields 

Wanted to sample smaller transverse fields to see how much compression could be achieved from lower transverse fields. 

<details>

<summary>sample_transverse_fields.sh</summary>


```bash
variable="0.05 0.025 0.01"

for var in $variable
do 
   # makes directory for pressure
   mkdir $var

   # copying the input file into the directory corresponds to thickness being run
   cp -r ./input.g4bl ./beam.txt ./HIFI_2D_symm.BLFieldMap ./$var

   # moves into the directory for thickness being sampled
   cd $var

   # prints the current working directory
   pwd 

   # prints which thickness the simulation is being run with 
   echo "Running simulation for variable = "$var

   # runs simulation in the correct thickness directory
   apptainer run --app g4blmpi ~/g4blmpi_muoncooling_20250821.sif 16 input.g4bl E_field_magnitude=$var > g4_out

   # puts zntuple data together
   mkdir zntuples
   mv Z* ./zntuples

   bash ~/bash/sort_time.sh

   # move to previous directory
   cd ..

done 



```


</details>


### Er = -0.05 MV/m

<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/8a0faead-7f55-4461-abb8-df2f23da5714" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/3265509a-695b-4b49-8457-4b32be211708" />

<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/45e1e0e7-e335-40fc-99c5-a6fcf77fae0b" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/fbbb0db5-df17-4e1f-b8a5-e4c7c490004c" />

<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/e9cd8c92-f18b-4c4a-98eb-36b877128cd8" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/ec2c7592-39b7-4280-a5df-bffd1c625d6d" />


### Er = -0.025 MV/m 

<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/0b929587-1855-4f5d-b5e4-8767bbc5d818" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/c45d6161-f0b1-44de-9491-893afbf6b52b" />

<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/51e1f6a9-eb7e-494a-9678-cceb872dfcec" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/51d96bda-e53e-481c-9544-7ec0a741d69b" />

<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/b7e678c3-b7fa-4acf-9aea-a533c4c35a18" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/5ae3c74b-44b8-459f-b0dd-84cf2aa70e4e" />

### Er = -0.01 MV/m 

<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/18d8b6e4-f07b-47a6-b30a-b7bd9391a86f" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/9aeb4772-26d0-4466-9c66-eb62da42f37b" />

<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/8e8a9e10-cb63-4884-8102-160b2bb7da1b" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/03ef2452-5b0b-4c70-b8fe-2baa3871fcde" />

<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/4bd794c5-9889-4fdb-bdf8-d13eba06d3ef" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/878ef1fb-fc3b-45a7-96dd-ed55a4b74f73" />


