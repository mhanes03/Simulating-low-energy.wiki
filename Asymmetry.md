## Asymmetry 

To calculate asymmetry used the equation shown below, in the python script 

$A\left(t\right) = \frac{N_{F} - \alpha N_{B}}{N_{F} + \alpha N_{B}}$

```python
import numpy as np 
import matplotlib.pyplot as plt

Det1 = '../no-efield/Det1.txt'
Det2 = '../no-efield/Det2.txt'

x,y,z,Px,Py,Pz,t_1,PDGid,EventID,TrackID,ParentID,Weight = np.loadtxt(Det1, unpack=True)
x,y,z,Px,Py,Pz,t_2,PDGid,EventID,TrackID,ParentID,Weight = np.loadtxt(Det2, unpack=True)

bins = np.arange(0,3000,100)
N_F, bin_edges = np.histogram(t_1,bins)
N_B, bin_edges = np.histogram(t_2,bins)

#print(N_F, N_B, bin_edges, bin_edges)

alpha = 1
A_noefield = (N_F - (alpha*N_B))/(N_F + (alpha*N_B))

#print(A)

plt.xlim(0,3000)
plt.xlabel("t (ns)")
plt.ylabel("A(t)")
plt.plot(bin_edges[:-1],A_noefield, color='tab:red', label='No E-field')

#plt.hist(t_1,bins=25)
#plt.hist(t_2,bins=25)

plt.legend()
plt.show()

```

* The asymmetry calculated is used often and so changed the code so that the asymmetry calculation is a function that can be called 


```python

def asymmetry(det1_t, det2_t, start, end, step, alpha):
    # Calculates the asymmetry, inputs are the time arrays from two detectors, bins array params and alpha value
    bins = np.arange(start,end,step)
    N_F, bin_edges = np.histogram(det1_t,bins)
    N_B, bin_edges = np.histogram(det2_t,bins)
    A = (N_F - (alpha*N_B))/(N_F + (alpha*N_B))
    
    return A, bin_edges
    
```


## Comparing no E-field and different fields 

* To see the difference in the asymmetry between the simulations, calculated the asymmetry for both positive field and no field 
* Then created a sub plot for different number of bins between 0 and 3000 ns 
* For this was done for 100,000 events first for 0.125 MV/m and no field and then 1e6 

### 0.125 MV/m 

<img width="787" height="806" alt="image" src="https://github.com/user-attachments/assets/4aa41eee-80d8-4f9e-8575-b457611e9ef9" />
<img width="787" height="806" alt="image" src="https://github.com/user-attachments/assets/77447da1-3738-49e6-8436-f5fa72553ade" />

## -0.125 MV/m 

* Not sure when the range over which the bins are used the asymmetry value for the negative field changes 

<img width="787" height="806" alt="image" src="https://github.com/user-attachments/assets/ebba36e5-ce70-4f67-afa8-facb32cc700a" />

<img width="787" height="806" alt="image" src="https://github.com/user-attachments/assets/2abaff4d-47dd-4dfb-bf4a-577849aabe3c" />



## Using the beamlossntuple for the beam file 

* In muCool any of the muons that have an energy less than 1 keV will not stop in the lead that is placed at the end of the cell to stop all the muons because any material that isn't helium for these muons has a nearly infinite mean free path
* This means that there are muons that are walking out of the cell and decaying outside the cell when they would be stopped by the lead in reality and suggests that not as many will have their positrons detected 
* To then get these muons to decay at the end of the cell chosen to use the beamlossntuple and make this a beam file and force those outside of the cell to be at the end 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/e1d0f511-c6f2-4cbe-b902-0baa2471a284" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/7d859151-f00c-43b4-89d1-537d7391883f" />

* To do this first take the muons that are beyond where they should have stopped in the lead - 143 mm using the bash command shown below 
* These are placed in their own file 

```bash

awk '$3 > 143' all_loss.txt > outside_cell.txt

```

* Then set the z position to 143 mm 
* First set the x and y positions to 0 mm because they had spread out after leaving the cell shown in the figure above 
* Will next try adding a distribution of x and y positions that are within the cell 

```python
import numpy as np

filename = './1e6/outside_cell.txt'
x,y,z,Px,Py,Pz,t,PDGid,EventID,TrackID,ParentID,Weight,Bx,By,Bz,Ex,Ey,Ez,ProperTime,PathLength,PolX,PolY,PolZ,InitX,InitY,InitZ,InitT,InitKE = np.loadtxt(filename, unpack=True)

z = 142 
x = 0 
y = 0 

with open('./1e6/beam.txt', 'a') as f:
		f.write('#x' + ' ' + 'y' + ' ' + 'z' + ' ' + 'Px' + ' ' + 'Py' + ' ' + 'Pz' + ' ' + 't' +  ' ' + 'PDGid' + ' ' + 'EventNum' + ' ' + 'TRACKID' + ' ' + 'Parent' + ' ' + 'Weight' +  ' ' + 'Bx' + ' ' + 'By' + ' ' +  'Bz' + ' ' + 'Ex' + ' ' + 'Ey' + ' ' + 'Ez' + ' ' + 'ProperTime' + ' ' + 'PathLength' + ' ' + 'PolX' + ' ' + 'PolY' + ' ' + 'PolZ'  + ' ' + 'InitX' + ' ' + 'InitY' + ' ' + 'InitZ' + ' ' + 'InitT' + ' ' + 'InitKE' + '\r\n')

f.close()

for i in range(0, len(Px), 1):

	with open('./1e6/beam.txt', 'a') as f:
		f.write(str(x) + ' ' + str(y) + ' ' + str(z) + ' ' + str(Px[i]) + ' ' + str(Py[i]) + ' ' + str(Pz[i]) + ' ' + str(t[i]) +  ' ' + str(PDGid[i]) + ' ' + str(EventID[i]) + ' ' + str(TrackID[i]) + ' ' + str(ParentID[i])+ ' ' + str(Weight[i]) + ' ' + str(Bx[i]) + ' ' + str(By[i]) + ' ' + str(Bz[i]) + ' ' + str(Ex[i]) + ' ' + str(Ey[i]) + ' ' + str(Ez[i]) + ' ' + str(ProperTime[i]) + ' ' + str(PathLength[i]) + ' ' + str(PolX[i]) + ' ' + str(PolY[i]) + ' ' + str(PolZ[i]) + ' ' + str(InitX[i]) + ' ' + str(InitY[i]) + ' ' + str(InitZ[i]) + ' ' + str(InitT[i]) + ' ' + str(InitKE[i]) + '\r\n')

f.close()

```

* After this use the terminal command below to combine the files 

```bash 

cat beam.txt beamlossincell.txt beamlossinwalls.txt in_degrader.txt in_lead.txt > new_beam.txt

```

* When running with this file the E-field was turned off to ensure that muons are not reaccelerated 
* Used the high energy physics too to ensure the muons just decayed where they were in the file and to prevent any non-physical treatment of low energy muons

## 0.125 MV/m 

<img width="787" height="806" alt="image" src="https://github.com/user-attachments/assets/fc9a328b-bbee-4a81-bdc3-a40eaeafae57" />

### Over 6000 ns 

<img width="787" height="806" alt="image" src="https://github.com/user-attachments/assets/b2011a50-f628-4fb3-ba70-3486eed4de44" />


## 1e6 events 

<img width="787" height="806" alt="image" src="https://github.com/user-attachments/assets/92470235-7fa9-4afd-bcf5-95e343593e3f" />

<img width="787" height="806" alt="image" src="https://github.com/user-attachments/assets/88112bde-aca4-4505-98b9-e7f8bffb26a5" />

## Comparing with the negative field 

<img width="787" height="806" alt="image" src="https://github.com/user-attachments/assets/2dfa4f8b-c74a-4fd4-b8fd-4dba1e088e29" />

## With negative field and beamloss beam file

<img width="787" height="806" alt="image" src="https://github.com/user-attachments/assets/aa6f802d-0a73-4b26-aa1c-9ca395f42395" />


## Optimise lead

