## Below Paschen for 1 bar 

* Ran simulations for 1 bar of helium for e-fields 0.5 to 0.9 in steps of 0.1 of the breakdown voltage
* Aim to see how far below the breakdown voltage can still get an equilibrium 
* Used a 10 keV pencil beam and a bar of helium over 1 m 
* For 1 bar the breakdown voltage, $V_{B}$, is approximately 1.02 MV/m 

## Runs done 

* $0.9V_{B}$ = 0.918 MV/m : Muons survive to 190 mm by 2000 ns 
* $0.8V_{B}$ = 0.816 MV/m : Muons survive to 140 mm by 2000 ns 
* $0.7V_{B}$ = 0.714 MV/m : Muons survive to 100 mm by 2000 ns 
* $0.6V_{B}$ = 0.612 MV/m : Muons survive to 60 mm by 2000 ns 
* $0.5V_{B}$ = 0.510 MV/m : Muons survive to 30 mm by 2000 ns 

## $0.9V_{B} = 0.918 \ MV/m$

![graph](https://github.com/user-attachments/assets/68b03c4c-7d79-46b0-9306-dac7278b9296)

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/cefb61fe-278d-41c8-91d9-df58080fc7ff" />
<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/2af70e07-f676-40e5-b3f2-44f2b54467bb" />


## $0.8V_{B} = 0.816 \ MV/m$

![graph](https://github.com/user-attachments/assets/12b474cc-6e4a-4648-8920-eae0e26b778b)

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/1aa591d1-7110-4008-8285-8da1e435cb35" />
<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/f351c41d-13ef-48d2-b28e-afdf8c86a358" />


## $0.7V_{B} = 0.714 \ MV/m$

![graph](https://github.com/user-attachments/assets/9aac284f-e1f5-4de9-816d-0051d49923ac)

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/5e440393-ca71-4d29-ac4e-f615cc9fd11b" />


## $0.6V_{B} = 0.612 \ MV/m$

![graph](https://github.com/user-attachments/assets/fc883fcd-19a2-4457-8538-366f524427f8)

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/d139f352-dd62-47b5-a3eb-db075bfab18e" />

## $0.5V_{B} = 0.510 \ MV/m$

![graph](https://github.com/user-attachments/assets/eb4b5671-bf58-49f9-8db8-edacbbf456a7)

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/7b7b49e3-face-442f-9245-df833b1b88ff" />


## Below Paschen for 100 mbar 

* Ran the optimiser for 100 mbar for E-fields with a Paschen factor between 0.5 and 1.0 for 100 mbar, target equilibrium energy was 200 eV 
* From the plot can see the optimum may be between 0.1 and 0.11 MV/m
* Second plot shows number of muons above and below the equilibrium bounds set in the optimiser. As expected higher E-fields have muons running to a higher energy and lower has more muons at a lower energy. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/0732f743-42ea-4237-bd17-32f2ad9d5128" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/bccb596c-458e-4920-98b9-56333dfb4ed8" />

* Below shows two of the higher efficiency parameters both show similar energy spreads and time spreads
* The higher voltage, 0.111 MV/m, has slightly smaller energy and time spread 
* The difference in the energy spread can be seen by the equilibrium distribution that both E-fields should reach at 2000 ns. The lower E-field, 0.103 MV/m, has slightly broader energy distribution whereas the higher E-field, 0.111 MV/m, has a sharper energy distribution. 

### Volt = 0.103 MV/m 

* Paschen factor = 0.7
* Captured = 66 %

![graph](https://github.com/user-attachments/assets/67b87f2d-7829-4a7b-b45d-d652179689e7)


### Volt = 0.111 MV/m 

* Paschen factor = 0.76
* Captured = 70 %

![graph](https://github.com/user-attachments/assets/4b0038eb-573c-401d-8805-5867331d0730)


### Comparing to stopping power that balances the E-field 

### E = 0.103 MV/m 

$S = \frac{E}{100 \rho} = 62.0 \ MeV \ cm^{2}/g$

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/f8a6b2fe-6f2b-4e9d-bc2c-71825f8ae1e8" />

### E = 0.111 MV/m 

$S = \frac{E}{100 \rho} = 66.8 \ MeV \ cm^{2}/g$

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/53298861-37b6-4fa6-8c6d-546331bcd7e7" />

### Other voltages 

* Wanted to check the energy and time spread for the other voltages
* Looking at right to the Paschen limit for 0.14 MV/m and then in between the optimum and higher Paschen limit, 0.125 MV/m. And for much lower voltage, 0.074 MV/m
* Can see from the corresponding stopping power equilibrium distribution why the energy and time spreads improve for higher voltages 
* 0.144 MV/m has the highest corresponding stopping and a much sharper energy distribution than 0.125 and 0.074 MV/m 
* The distribution for 0.074 MV/m has two equilibriums, seen in the early z values well but because they are much lower energy take over 2000 ns to get further into the cell 

### Volt = 0.125 MV/m 

* Paschen factor = 0.85
* Captured = 66 %
* Above 200 eV equilibrium = 24 %
* Below 200 eV equilibrium = 38 % 

![graph](https://github.com/user-attachments/assets/1ad0f9f2-a324-41af-bf75-14fc88957af8)

$S = \frac{E}{100 \rho} = 75.3 \ MeV \ cm^{2}/g$

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/6c3addd7-cfca-4f30-b53d-29d5e56c8c5c" />

### Volt = 0.144 MV/m 

* Paschen factor = 0.98
* Captured = 56 %
* Above 200 eV equilibrium = 38 %
* Below 200 eV equilibrium = 24 % 

![graph](https://github.com/user-attachments/assets/26a4a208-1a04-4f77-8276-d31b3a6b6005)

$S = \frac{E}{100 \rho} = 86.7 \ MeV \ cm^{2}/g$

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/24f4fb4a-5c44-4947-9d76-ae16f9a73915" />


### Volt = 0.074 MV/m 

* Paschen factor = 0.5 
* Captured = 16 % 
* Above 200 eV equilibrium = 0.25 %
* Below 200 eV equilibrium = 85 %

![graph](https://github.com/user-attachments/assets/cfbbbd49-3f64-4c60-886d-614089d4bdec)

$S = \frac{E}{100 \rho} = 44.6 \ MeV \ cm^{2}/g$

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/cc7bde68-006d-40a5-bb84-8d219dae4826" />
