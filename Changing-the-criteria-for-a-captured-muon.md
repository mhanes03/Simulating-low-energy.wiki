## Changing criterion for a captured muon 

### Previous criteria 

* A muon was captured by the algorithm if its energy was less than 5 keV 
* This is because it is assumed to have lost energy and reached equilibrium
* But this criteria could count muons that are stopping in the helium or ones at a different equilibrium than the one that is desired 

```python

E_limit = 0.005
N = (E > E_limit).sum()

N_less = (E < E_limit).sum()

```

### New criteria 

* This criteria aims to guide the optimiser to only find candidates for a particular equilibrium energy 
* This is done by checking if muons are in an energy range 
* This is shown below, where N is the number of muons not in the region and N_eqm are the ones in the energy range defined for the equilibrium energy chosen
* The equilibrium energy region is defined by E_mean, spread and std (standard deviation). The region is the energies three standard deviations from the mean

```python

E_mean = 0.0007
spread = 0.14 
std = E_mean*spread

E_low = E_mean - 3*std
E_high = E_mean + 3*std 

N_less = (E < E_low).sum()
N_high = (E > E_high).sum()

N = N_less + N_high
	
# captured muons 
N_eqm = len(E) - N


```