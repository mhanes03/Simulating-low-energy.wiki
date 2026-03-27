## Estimating background 
### How many muons lost in each part of the cell

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/cfdbeb08-701a-48d1-9c11-8e0adb9619a7" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/e38fbe91-1d5b-45db-b095-a89eccd7eb05" />


### How many muons are lost in the degrader :

### Method one 

* Estimating the number of muons stop in the degrader by using the length of the beamlossntuple with the follow requirements 

```

beamlossntuple in_degrader filename=in_degrader require=(z<$cell_start&&z>$cell_start*0.7&&PDGid==-13&&(x*x+y*y<24**2)) format=asciiExtended

```

 
### Method two 

* How many entries are in the Z10 zntuple 



