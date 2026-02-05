## Changing criterion for a captured muon 

To check that the muons the optimiser classifies as a captured is one that reached equilibrium instead of a stopped muon changed it so that the muon is captured if it satisfies : 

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

N is what is returned by the function and so the optimiser will mutate the parameters to minimise this value, hopefully maximising N_eqm. The aim was to get the optimiser to find parameters that produce the desired equilibrium energy which is set as E_mean with a spread chosen, and to test whether it was equilibrium was to calculate how many muons lay within the distribution of the equilibrium energy. And ask the optimiser to minimise the number of muons that do not fall within the range 