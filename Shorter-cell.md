## Shorter cell

### Cell walls of the shorter gas cell in g4beamline 

* Yellow shows the helium gas 
* Green shows the inner peek cell walls
* Blue shows PTFE cell wall
* Red shows the outer peek cell wall 

<img width="522" height="418" alt="image" src="https://github.com/user-attachments/assets/f7fdb47d-072d-44f2-8e41-6d9ecddcc9a3" />

Cell walls are defined as shown below, with the materials defined for peek and ptfe as they are not predefined in Geant-4

```
material peek density=1.32 C,0.559 H,0.353 O,0.088

tubs outer_peek outerRadius=23.5 innerRadius=17.5 length=$cell_length material=peek color=1,0,0

tubs inner_peek outerRadius=16 innerRadius=12 length=$cell_length material=peek color=0,1,0

place outer_peek z=$cell_start+($cell_length*0.5)
place inner_peek z=$cell_start+($cell_length*0.5)

material ptfe density=2.2 C,0.333 F,0.667 

tubs plastic outerRadius=17.5 innerRadius=16 length=$cell_length material=ptfe color=0,0,1

place plastic z=$cell_start+($cell_length*0.5)


```

### Virtual detectors at the start and end of the cell

```
virtualdetector Det innerRadius=32 radius=109 length=1 format=ascii color=1,0,1

place Det z=$cell_start rename=Det#
place Det z=($cell_length+$cell_start) rename=Det#

```

<img width="573" height="396" alt="image" src="https://github.com/user-attachments/assets/367bba84-9ad9-4506-bfb4-56dd4bbeb940" />

Each cell walls has an associated virtual detector as well in the hope of finding out how many muons hit each cell wall

```
virtualdetector peek_outer radius=23.5 innerRadius=17.5 length=130 format=ascii color=invisible
virtualdetector plastic radius=17.5 innerRadius=17.35 length=130 format=ascii color=invisible
virtualdetector peek_inner radius=16 innerRadius=12 length=130 format=ascii color=invisible

place peek_outer z=($cell_start+$cell_length/2)
place plastic z=($cell_start+$cell_length/2)
place peek_inner z=($cell_start+$cell_length/2)

```

### Beamlossntuples

Defined two beamlossntuples, one for the muons that have stopped in the gas cell and those that stopped between the degrader and the gas cell to estimate how many don't make it to the cell.
```
beamlossntuple beamlossincell filename=beamlossincell require=(z>$cell_start&&z<$cell_start+$cell_length&&(Pz*Pz+Py*Py+Px*Px)<0.0001&&PDGid==-13&&(x*x+y*y<$cell_radius*$cell_radius)) format=asciiExtended

beamlossntuple in_degrader filename=in_degrader require=(z<$cell_start&&z>$cell_start*0.7&&(Pz*Pz+Py*Py+Px*Px)<0.0001&&PDGid==-13&&(x*x+y*y<$cell_radius*$cell_radius)) format=asciiExtended

```

## Preventing overlap between cell walls

* Added 0.1 mm between each of the cell walls and the gas cell so that there is no overlap in the simulation 
* Did the same for the virtual detectors 
* Increased the radius of the magnetic field so it uses the radius of the big peek radius instead of the gas cell 

<img width="581" height="457" alt="image" src="https://github.com/user-attachments/assets/2d0624b7-2c69-4781-93fa-fb89b7651c87" />
<img width="512" height="402" alt="image" src="https://github.com/user-attachments/assets/721becab-79d9-4a7d-ab02-4a879c14cd36" />

