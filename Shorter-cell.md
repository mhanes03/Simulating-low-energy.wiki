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

