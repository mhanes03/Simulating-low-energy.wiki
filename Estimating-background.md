## Estimating background 
### How many muons lost in each part of the cell

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/78b06286-d107-4e31-a56a-627190de36ba" />

### No E-field 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/d2e18e63-dea9-42a6-98b9-2038877d8f86" />


### How many muons are lost in the degrader :

### Method one 

* Estimating the number of muons stop in the degrader by using the length of the beamlossntuple with the follow requirements 

```

beamlossntuple in_degrader filename=in_degrader require=(z<$cell_start&&z>$cell_start*0.7&&PDGid==-13&&(x*x+y*y<24**2)) format=asciiExtended

```

 
### Method two 

* How many entries are in the Z10 zntuple 



