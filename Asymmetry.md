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

### 0.125 MV/m 

<img width="787" height="806" alt="image" src="https://github.com/user-attachments/assets/4aa41eee-80d8-4f9e-8575-b457611e9ef9" />
<img width="787" height="806" alt="image" src="https://github.com/user-attachments/assets/77447da1-3738-49e6-8436-f5fa72553ade" />

### -0.125 MV/m



## Using the beamlossntuple for the beam file 

