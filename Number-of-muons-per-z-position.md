# Number of muons per z position

Wanted to find the number of muons at each z position and the average energy that it achieves at this z position, this was to see where in the cell that the equilibrium energy is reached and how many muons it can retain. This is to inform how long the frictional cooling section of the cell should be to achieve the desired equilibrium energy while keeping as many muons as possible. Four parameter sets were chosen from previous simulations as shown below. 

* Parameter set one : P = 5 mbar, T = 290 K, E = 45.6 kV/m 
* Parameter set two : P = 5 mbar, T = 290 K, E = 6.25 kV/m 
* Parameter set three : P = 5 mbar, T = 290 K, E = 32 kV/m
* Parameter set four : p = 5 mbar, T = 290 K, E = 1.5625 kV/m

The plots shown below show the results for the four parameter sets specified above, the first plot shows the average energy versus z position taken from the profile tuple. This first plot demonstrates that the average energy reaches the predicted equilibrium energy from the stopping power curve after about 200 mm for each electric field sampled. Whereas the second plot shows the average energy versus z with a colour bar to indicate how many muons where at each z position but taken from the zntuple. The energies reached in these plots disagree with the profile data as well as the input energies set in the input file. This suggests that there is something missing in the input file, or the profile and zntuple collect the data differently and so produce different results.

<img width="613" height="437" alt="image" src="https://github.com/user-attachments/assets/d9842ecf-60b6-4ff7-a458-f89191064d13" />

<img width="686" height="500" alt="image" src="https://github.com/user-attachments/assets/fe68d1e2-c498-4512-84cb-40ba8aed68dd" />

After looking at the results from run one of the parameter set one realised that the magnetic field was not put into the helium cell and so the next runs were with the magnetic field turned on to see how this changed how the muons reached equilibrium 

# Parameter set one 

## Run one 

## Run two 

With the magnetic field 



# Parameter set two 

## Run one 

<img width="360" height="250" alt="image" src="https://github.com/user-attachments/assets/0f15c178-8b96-40ad-a79d-44a205948879" />


# Parameter set three

# Parameter set four 

