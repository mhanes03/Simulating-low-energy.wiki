## Conical magnetic field 

Found a paper [15] which details the focusing effects of solenoid configurations for a laser plasma accelerated proton beam, using a solenoid set up shown below. The first picture shows just the set up of the solenoid configuration, and the second picture shows how this configuration affects the different energy protons, the last picture is the result of the optimised set up. Can see that the solenoid configurations focus the beam effectively and where the beam ends up in z changes depending on the energy of the proton. The lower energy protons appear to be more affected by the magnetic field and are focused sooner in z than the higher energy protons, this has been optimised in the last picture where the 4 MeV protons focus to a point after the second solenoid. 

<img width="885" height="449" alt="image" src="https://github.com/user-attachments/assets/fe8dbc69-e7d0-4145-bad9-21e49026e0fa" />
<img width="885" height="449" alt="image" src="https://github.com/user-attachments/assets/d0630d04-4e2c-4e75-a98f-94f7fa36d123" />
<img width="885" height="449" alt="image" src="https://github.com/user-attachments/assets/9b11bc20-c03d-4191-b19f-0bdde6ab4c54" />

## Main points from the paper 

The purpose of the paper was to produce a configuration that was able to focus the proton beam to a mm scale spot, to achieve they varied the radius of the solenoid and the wire, the axial and radial pitch, and the number of turns.

## Coils simulated 

### The first solenoid  :

* Conical solenoid has 70 turns, R0 = 1.5 cm, wire radius = 1 mm, axial pitch = 2.5 mm and radius pitch = 0.4 mm, current = 20 kA 
* Peak magnetic field = 9 T

### The second solenoid : 

* Cylindrical solenoid has 50 turns, R = 4 cm, wire radius = 1 mm, axial pitch = 2.5 mm, current = 16 kA 
* Peak magnetic field = 6 T

While simulating they added an additional 20 turns to this solenoid to strengthen the focusing for the higher energy protons

First focus point was 22.5 cm along the propagation axis, radius 1.7 mm, the second focus point was at 56.5 cm and radius of 4.5 mm for the 4 MeV protons shown in the plot above. 

For the 5 MeV protons the first focal point was at 28.7 cm, the second focus point was 22 cm from the exit of the configuration

Conical coils are used in : 
* Alongside plasma jets in advanced plasma experiments, used for guiding, confining or stabilising plasma jets  
* Space plasma thrusters, materials research, high energy plasma experiments and fusion research

An alternative to using a conical coil is using an electron plasma (Gabor) lens, this exploits the electrostatic fields from the plasma to focus the proton beam. Gabor lenses are a good approach for providing strong focusing, it does this by using a trapped cloud of electrons. These lenses have the potential to reduce the magnetic field, for example a field of 0.06 T is needed for a focal length of 1 m with a Gabor lens, without the lens the field would need to be 2.6 T [16]. 

### Focal length equation of a solenoid

$\frac{1}{f} = \frac{B^{2} l_{coil}}{4\left( \frac{p}{q} \right)^{2}}$

Where f is the focal length, B is the axial magnetic field, $l_{coil}$ is the total length of the coil, and p and q are the momentum and charge of the particle. 

## In FEMM 
First tried to recreate the solenoid system from the paper, from the paper think the arrangement is as shown below, the length of the coils may be not be accurate to the system in the paper. 

<img width="889" height="393" alt="image" src="https://github.com/user-attachments/assets/cd0e4cab-ec5f-4efe-9b6b-665809dd3f1c" />

### Recreating the scheme from the paper above 

Below shows the results from implementing the solenoids shown in scheme above, and the second image shows them being implemented into G4Beamline. Not sure if the map is plotting itself more than once because one end looks like fringe fields interacting. 

<img width="869" height="444" alt="image" src="https://github.com/user-attachments/assets/1da8b2fe-a04a-41e9-8848-c5dcebaca3f9" />
<img width="594" height="459" alt="image" src="https://github.com/user-attachments/assets/be926e29-21a7-4ec3-bfbf-07317656d98a" />

## 2D Gaussians 

These are the initial simulations carried out after producing the fieldmap shown above. Realised after attempting to add virtual detectors that the field was not centered correctly and so the field started at -250 mm instead of 0 mm. In these simulations we have a gaussian beam with 5 mm sigma in x and y to give a more realistic beam spot to the simulation. The muons only have the magnetic field to affect them as there is no helium in these simulations because assumed these muons were at transport energy, between 10-30 keV, and would be transversely compressed. 

Using the equation from the paper for the focal length with a solenoid the focal length equation was predicted to be very small ~ 10 $^{-4}$ m. The plots below show the beam spot at different z positions, it looks that though the field map is incorrectly placed that it is compressing the beam still. 

<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/b1a4ddf9-e59e-4f05-a6c7-9013abe5005c" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/34d0f660-f72b-4cbf-8987-7b1cb5156e01" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/b3e387d0-beca-45e3-8a2c-b71a56a497c0" />

<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/a537d6a1-9ddb-41ae-bf49-cc95b42fb3d2" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/cf32dd01-16a5-4bb2-8b6e-5cb8f963d638" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/3d77084e-6c97-48d8-80f9-bd77e34d8fc9" />


## Recentring the fieldmap 

In the initial simulations the fieldmap wasn't centred properly and so the muons were not entering from the right part of the field map, but using virtual detectors think the map is correct now. Below shows the coordinates of the two solenoid system. 

<img width="850" height="350" alt="image" src="https://github.com/user-attachments/assets/ed4af1c9-61ec-45f6-aac6-5bbf99d0d8ec" />

```
param cell_length=500

fieldmap conical filename=recreate_paper.BLFieldMap

# field lines shown in visualisation
fieldlines exit=1 center=0,0,10 nLines=100

place conical z=$cell_length/2 current=9

virtualdetector Det_one radius=30 length=10 format=asciiExtended 
virtualdetector Det_two radius=30 length=10 format=asciiExtended color=1,0,0
virtualdetector Det_three radius=30 length=10 format=asciiExtended color=0,1,0
virtualdetector Det_four radius=30 length=10 format=asciiExtended color=0,0,1

place Det_one z=-50
place Det_two z=0
place Det_three z=60
place Det_four z=-240
```

<img width="463" height="273" alt="image" src="https://github.com/user-attachments/assets/54f3f048-4649-47eb-abad-e9a96e187e71" />

### Gaussians 

<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/1ebbc6c2-9fec-4451-9bfa-77ae18bd1337" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/27d24fa0-065c-49d5-9b8b-5a63b41ae32e" />

<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/40cc6a67-e585-4f4d-aafd-def77d4cbc52" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/61e7b484-ce73-4109-88bb-4372a65c6a9b" />

<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/05d31302-e3bc-4d85-9ed5-20a7d7e0b01e" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/df646b8a-fea3-45aa-8775-0c97f6dc3b3c" />


<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/26ab0b21-9b96-4a03-80b3-15ec44650360" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/1f5bc366-aa94-41f6-b297-9e6e42ff78e8" />


<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/c9073acd-2a6e-44bc-ab00-100ed53ad9b9" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/8d2a2081-c7fa-4f7a-8f20-d88aa716f2f7" /> 

<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/27316c8d-83f5-446c-97b7-065e817547ce" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/9e58c608-dcae-4332-8fc1-77391ba8353c" />

<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/be99a89c-5184-4e50-968e-29d2e583490a" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/c78a7a3b-3a19-479c-84dc-acf5e03c3f9b" />

<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/22b60f02-b2b8-4fe9-80fc-46a3a231f94b" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/2e049a4b-5a2a-4cde-af03-c97734cd985b" />


<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/43cf304d-ecd4-4504-9ec7-7b38dede7472" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/f0ffbb13-353c-427f-ad36-ab5577aa7880" />

<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/416c36d8-a42b-4ca0-b962-dc1b0424060a" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/02925f06-6aaf-47a5-a40a-6d84dc24288c" />

## Spin polarisation! 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/858c8824-11b4-4156-9a9f-8bc6f8371809" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/203aabf6-88cd-4784-91b8-cbd2de2686b3" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/8a23c856-95dc-4fc2-9413-26e8f3fbd348" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/05b53e12-63c6-4da4-aa70-0d00c8ef6b73" />



## Lower current in the solenoid 

<img width="869" height="444" alt="image" src="https://github.com/user-attachments/assets/1f8e5282-b505-4c64-ac95-5ccab53f1d20" />
<img width="428" height="263" alt="image" src="https://github.com/user-attachments/assets/2803349d-52a3-4f31-ab5e-e9674c90ae36" />



## Gaussians from the virtual detectors

<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/f7200e62-72ae-40b1-84f2-b2a8daf2d84e" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/0fc43cb7-411f-4e09-b85c-1cb1ca2b3b27" />

<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/30edd69d-7aba-483a-91f7-2cba875b95f1" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/5c92391a-cb77-44e3-86b0-54a94854bc8f" />

<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/ce775be5-0c68-4224-97e5-97f6c51cc856" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/1bf48dfc-43e0-4367-b550-096dfb3aedbf" />

<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/2ac3079a-ebff-469b-855e-175aa0103421" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/1708675d-01da-4b38-93c5-58d040b22ea2" />

<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/42adf41d-54bb-4f40-b065-8442f3784ffb" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/9edbe3c6-d74b-4c57-8025-a12e5b7e2e33" />

<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/adf28918-a4bc-47b0-832f-c29438ad08cc" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/dcdbe2b0-b0a7-4013-945a-9fbecbbf083f" />

<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/82e3fd59-288e-425f-b8fd-d71f6532a213" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/89a2ae7d-1a71-4ea1-b960-a91492492000" />


### Conical solenoid and a coil 

* Pure iron used 
* R1 = 60 mm R2 = 5 mm 
* Coil and solenoid separation = 10 mm 
* Coil length = 5 mm Conical solenoid length = 1000 mm
* z1 = 10 mm  z2 = 1015 mm

<img width="869" height="444" alt="image" src="https://github.com/user-attachments/assets/ea290f3f-9837-4cbf-b0ff-1864e27eed8a" />

From the equation for the focal length think that the choice of length the solenoid may have made the focal point very small because they are inversely proportional. This is because from the plots below there is no focusing happening for the beam spot. 

<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/fbee89ac-1666-4912-b8b8-71de1403e1a7" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/c29f8e86-ea10-426e-850d-cc4e35740ecc" />

<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/348b79ba-cfbf-40ab-a896-5815ee8e935f" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/6070939e-5510-4604-9eb8-dd9ca27ba94e" />

<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/09c925fa-76f2-4ec1-914a-125b37528705" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/57b95925-6dc1-42b6-a0b1-1e8dd7d437e9" />

<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/8001091e-3eb4-40c4-aa13-80b5e22ba59f" />
<img width="373" height="346" alt="image" src="https://github.com/user-attachments/assets/60ae457a-a70d-4ab3-a962-f03c224fab3f" />

Think the field map was not centred properly and so ran it again below but used a pencil beam first to test like the simulations done above for the solenoid system. 

## Recentring the fieldmap

Wanted to make sure that the field map was where thought it was, so have used virtual detectors to label where in z the field is. From the visualisations it looks like the map has been reflected on the left side, not clear why unsure if it is because of the flip command used. 

<img width="585" height="456" alt="image" src="https://github.com/user-attachments/assets/52b5a80f-99e9-47a2-984f-b9c7bccf6eff" />
<img width="427" height="161" alt="image" src="https://github.com/user-attachments/assets/356e23dd-f09e-4dff-901e-f78c50667029" />

