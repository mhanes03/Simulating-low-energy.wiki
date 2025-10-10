# Number of muons per z position

Wanted to find the number of muons at each z position and the average energy that it achieves at this z position, this was to see where in the cell that the equilibrium energy is reached and how many muons it can retain. This is to inform how long the frictional cooling section of the cell should be to achieve the desired equilibrium energy while keeping as many muons as possible. Four parameter sets were chosen from previous simulations as shown below. 

* Parameter set one : P = 5 mbar, T = 290 K, E = 45.6 kV/m 
* Parameter set two : P = 5 mbar, T = 290 K, E = 6.25 kV/m 
* Parameter set three : P = 5 mbar, T = 290 K, E = 32 kV/m
* Parameter set four : p = 5 mbar, T = 290 K, E = 1.5625 kV/m

The plots shown below show the results for the four parameter sets specified above, the first plot shows the average energy versus z position taken from the profile tuple. This first plot demonstrates that the average energy reaches the predicted equilibrium energy from the stopping power curve after about 200 mm for each electric field sampled. Whereas the second plot shows the average energy versus z with a colour bar to indicate how many muons where at each z position but taken from the zntuple. The energies reached in these plots disagree with the profile data as well as the input energies set in the input file. This suggests that there is something missing in the input file, or the profile and zntuple collect the data differently and so produce different results.

<img width="613" height="437" alt="image" src="https://github.com/user-attachments/assets/d9842ecf-60b6-4ff7-a458-f89191064d13" />

<img width="686" height="500" alt="image" src="https://github.com/user-attachments/assets/fe68d1e2-c498-4512-84cb-40ba8aed68dd" />

After looking at how the mean was calculated and calculating it from gnuplot for each of the zntuples realised that the mean was being calculated slightly wrong by the python script and now the values agree. This agreement is shown below, from these plots can see that more muons are being retained in the higher voltage parameter sets - 32 kV/m and 45.6 kV/m - this may be because the equilibrium is higher on the stopping power curve and is near the stable equilibrium of 1 keV. The lower voltages may also have more low energy mechanisms happening that do not occur for the higher as they are close to where elastic scattering is dominant. 

<img width="630" height="459" alt="image" src="https://github.com/user-attachments/assets/356665a8-1b9c-4224-948d-4782b06ed8c6" />


After looking at the results from run one of the parameter set one realised that the magnetic field was not put into the helium cell and so the next runs were with the magnetic field turned on to see how this changed how the muons reached equilibrium. As shown below the equilibriums are reached differently when the magnetic field is switched on, this would be because the muons are now remaining in the helium much longer than previously. The difference between the low and high electric fields are more evident in these plots, with the low electric fields being unable to reach the end of the cell. The number of muons reaching past 200 mm drops more for the lower electric fields. This may be because for these lower fields - 6.25 and 1.56 kV/m - the dominant energy loss mechanisms is elastic and so there may be muons back scattering and so they cannot move forward through the cell. This is supported by the plots shown below in comparing number of muons at each z position for parameter sets.

<img width="512" height="333" alt="image" src="https://github.com/user-attachments/assets/f0412b04-6ae9-4053-9b10-bfa718557d7c" />


<img width="623" height="457" alt="image" src="https://github.com/user-attachments/assets/f074f6f3-de1f-49ba-b077-2aa448e15ee8" />


# Comparing number of muons at each z position for parameter sets


<details>

<summary>how_many_muons.gpl</summary>

```
# Load styles
load "~/gpls/nature.journal"
load "~/gpls/bluegold-sl.colour"

set format x '%1.0f'

set term pngcairo
set key top right

#set cblabel 'Number of muons'


set output 'number_of_muons_zntuples_palette.png'

set multiplot layout 2,2 columns
set key samplen 2 spacing .5 font ",10"

set cblabel font ",11"

#set ylabel font ",11"

set xtics (0,300,600,900)

set logscale cb
set format cb "10^{%T}"
set cbrange [1e0:1e4]
set cblabel '<E> (eV)'
set cblabel offset 1.25 font ',10'

# Set axis labels
set ylabel "Mean energy (eV)"
set xlabel "z (mm)"

set palette rgb 10,12,14
set palette rgb 33,13,10
set colorbox

# Set axis labels
set xlabel "z (mm)"
set ylabel "N/N_{total}"

p[-10:1010][0:2] 'param_one/run_four/E_mean_no_muons_z.txt' u 1:($3/10000):($2*1e6) w l palette title 'E = 45.6 kV/m'

p[-10:1010][0:2] 'param_two/run_three/E_mean_no_muons_z.txt' u 1:($3/10000):($2*1e6) w l palette title 'E = 6.25 kV/m'

p[-10:1010][0:2] 'param_three/run_three/E_mean_no_muons_z.txt' u 1:($3/10000):($2*1e6) w l palette title 'E = 32 kV/m'

p[-10:1010][0:2] 'param_four/run_twoo/E_mean_no_muons_z.txt' u 1:($3/10000):($2*1e6) w l palette title 'E = 1.56 kV/m'

unset multiplot

set key samplen 2 spacing 1 font ",12"

set xtics (0,200,400,600,800,1000)

set output 'number_of_muons_zntuples_one_plot.png'

p[-10:1010][0:2] 'param_one/run_four/E_mean_no_muons_z.txt' u 1:($3/10000) w l title 'E = 45.6 kV/m', \
  'param_two/run_three/E_mean_no_muons_z.txt' u 1:($3/10000) w l title 'E = 6.25 kV/m', \
  'param_three/run_three/E_mean_no_muons_z.txt' u 1:($3/10000) w l title 'E = 32 kV/m' ,\
  'param_four/run_twoo/E_mean_no_muons_z.txt' u 1:($3/10000) w l title 'E = 1.56 kV/m'

exit 
```


</details>


The plot shown below shows the percentage of muons that reach each z position, this was calculated using the number of muons at each zntuple divided by the initial number of muons put into the simulation - 10 000. This shows that for the low electric fields - 1.56 and 6.25 kV/m - there appears to be muons back scattering and being in the early z positions as the percent is greater than one. Whereas the higher electric field values - 32 and 45.6 kV/m - remain constant until 200 mm this suggests the muons are moving more into the cell. 

<img width="407" height="300" alt="image" src="https://github.com/user-attachments/assets/a2749d19-1ffc-4620-b7d5-7b913fe10e93" />

<img width="627" height="442" alt="image" src="https://github.com/user-attachments/assets/ad0b723d-3a17-44de-9ffa-72779fd99382" />



# Parameter set one 

* Pressure = 5 mbar 
* Temperature = 290 K 
* Electric field = 45.6 kV/m 
* Input energy = 10 keV

This shows the average energy as a function of z for the parameter set one, the expected equilibrium energy was approximately 1 keV which the average get very close to at between 800 and 900 eV. The plot is smooth up until approximately 300 mm where it appears there are less muons at that position and so the average is very unstable. This can be seen in the average energy versus z position with the colour bar below, the colour bar indicates how many muons there were for each average energy and z position. This plot shows that the number of muons drops to half the starting amount after 200 mm and decreases steadily as they move through the cell. 

<img width="363" height="256" alt="image" src="https://github.com/user-attachments/assets/1958e81c-40d0-436d-a750-7dc6a030f1b3" />

<img width="485" height="315" alt="image" src="https://github.com/user-attachments/assets/c2d57908-4d2c-4671-a34f-2c638dc56930" />

Below shows the x versus y plot to show that applying the magnetic field ensures that the muons stay in the helium 

![x_y_one](https://github.com/user-attachments/assets/98a6b347-7ee0-460a-a3dd-b322d80c78f8)

The energy versus time gif shown below indicates a narrow time spread of the muons that appears to remain relatively constant. In the first 500 ns the muons seem to lose enough energy that they are all below 1 keV, the expected equilibrium, by 200 mm into the cell. In these first 500 ns the energy spread is the largest and then reduces to a constant spread between 300 and 500 mm with a clump forming close to the equilibrium energy for the rest of the cell, with a few lower muons appearing. 

![energy_v_time_log](https://github.com/user-attachments/assets/3a21e846-0e07-4872-b4e5-af9124f8f5cd)


# Parameter set two 

* Pressure = 5 mbar 
* Temperature = 290 K 
* Electric field = 6.25 kV/m 
* Input energy = 500 eV

From the average energy versus z position plot below it is clear that this parameter set was unable to move through the entire 1000 mm cell and that many of the muons appear to not move further past 200 mm, as the smoothest of the plot decreases from here. This is also seen in the plot below which indicates the number of muons for each position. 

<img width="366" height="300" alt="image" src="https://github.com/user-attachments/assets/0daafb0a-8dad-4cea-ae00-a91669437492" />

<img width="470" height="300" alt="image" src="https://github.com/user-attachments/assets/ab162119-00a6-454f-8ed4-bcae055a0984" />

![x_y_one](https://github.com/user-attachments/assets/1b9f05cd-7685-46ce-8682-7cf2e31337c9)

The energy versus time shown below suggests that the lower electric field has a larger time and energy spread, this may be because this parameter set had a lower input energy of 500 eV and so would be approaching the region where elastic scattering dominates. 

![energy_v_time_log](https://github.com/user-attachments/assets/c47a3323-f0a1-4dac-a866-50e4286d8504)

# Parameter set three

* Pressure = 5 mbar 
* Temperature = 290 K 
* Electric field = 32 kV/m 
* Input energy = 10 keV

The energy versus z plots shown below indicate that more muons are remaining for this electric field, the convergence to the average equilibrium looks more stable and close to the expectation. From the plot with the colour bar of the number muons can see that by the end of cell 2000 muons remain so 0.2. 

<img width="376" height="270" alt="image" src="https://github.com/user-attachments/assets/e7d9c8c6-12e7-4743-bb57-5db3c756a407" />

<img width="468" height="300" alt="image" src="https://github.com/user-attachments/assets/9d4dfade-ef29-4c8e-9fc5-847be9a997e4" />

![x_y_one](https://github.com/user-attachments/assets/48d0c6a3-a3c2-4b78-87e9-e938b84ea42c)

The time spread seems to be small like for 45.6 kV/m in comparison to the lower electric fields (6.25 and 1.56 kV/m) this suggests that higher energy input and higher equilibrium energy means that the muons can move through the cell faster. This may be because a lower energy means that there will be more interactions and so will take the muons longer to leave the cell. 

![energy_v_time_log](https://github.com/user-attachments/assets/56fcda45-40c4-46f3-b43e-1c618ccf3425)


# Parameter set four 

* Pressure = 5 mbar 
* Temperature = 290 K 
* Electric field = 1.56 kV/m 
* Input energy = 500 eV

From the plots below it is clear that the muons do not make it through the cell and the number of muons falls off before they can reach the equilibrium energy of approximately 200 eV. After 320 mm no muons move through the cell 

<img width="372" height="300" alt="image" src="https://github.com/user-attachments/assets/a65712f9-3229-4c99-924a-2640dd2a02cb" />

<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/c2a7aa5a-6356-44d0-b733-7d7805beae0c" />


![x_y_one](https://github.com/user-attachments/assets/3c038cf2-ddb1-438e-a081-c1a05573e7ea)


From energy versus time gif as a function of z shown below can see that the time spread is much larger than for the other parameter sets shown above, the energy spread is also much larger than the other parameter sets. 

![energy_v_time_log](https://github.com/user-attachments/assets/79d5c54b-c3a8-4e34-b373-62078212543a)


# Sampling between 20 - 50 kV/m

From the simulations above the most promising parameter sets were the 45.6 kV/m and the 32 kV/m and so decided to simulate the electric fields between 20 and 50 kV/m in steps of 10 kV/m for the same density. This was to see how the equilibrium energy changed but also how many muons remained for each electric field. Below shows the plots of the number of muons at each z position divided by the number of muons put into the simulation. From this it is clear that 20 kV/m retains the most muons over the whole cell, with the number of muons remaining constant over most of the cell at approximately 0.6 of the starting muons. The lowest that it falls is 0.5 at 1000 mm. The number of muons for the other electric fields each decrease as the z position increases, the rate at which this happens increasing with the field. 

<img width="340" height="259" alt="image" src="https://github.com/user-attachments/assets/0d1aeafb-0637-4089-ae19-dfab838b666c" />

<img width="489" height="349" alt="image" src="https://github.com/user-attachments/assets/48d692b9-33a9-4344-aa9f-87b00bdad967" />

From the plot shown below, that shows the average energy versus z position with the colour bar indicating how many muons are at each point, you can see that the higher electric fields, 40 and 50 kV/m, lose the most muons over the cell both dropping below 100 muons this may be because for these electric fields the charge exchange cross section is larger. This means that more muons may be lost to muonium formation than the lower electric fields as they are further from an equilibrium 1 keV which is close to the peak of muonium formation. 

<img width="631" height="464" alt="image" src="https://github.com/user-attachments/assets/d04913d5-2d48-4e23-aa12-68da9c9e2738" />


Below shows the energy versus time gifs as a function of z for each of the electric fields simulated, from these it is evident that the time spread seems to decrease as the field increases but the energy spread remains relativity the same. This may be because a lower field accelerates the muons less and so they would move slower than a higher electric field and so take longer to move through the cell. The main difference between the plots is the number of muons that are retained in the gif as there are more for the lower fields than the larger as indicated by the plots shown above. 

## E = 20 kV/m 

![energy_v_time_log](https://github.com/user-attachments/assets/1386cb11-ea48-484b-87b2-dcb0a3eb46ca)

## E = 30 kV/m

![energy_v_time_log](https://github.com/user-attachments/assets/de0b02f1-8510-4641-95dc-f4c7b9e426ec)


## E = 40 kV/m

![energy_v_time_log](https://github.com/user-attachments/assets/34df2da7-4429-4e65-8872-c7c16b0625c6)



## E = 50 kV/m

![energy_v_time_log](https://github.com/user-attachments/assets/6029da2b-f530-49b8-9410-9d211ff93076)

From this can see that to keep more muons should keep the density and electric field so that the stopping power is in the region between 240 - 600 $MeV \ cm^2/g$ with a higher stopping reducing the time spread of the muons but also decreasing the number of muons that are able to reach the end of the cell. 
