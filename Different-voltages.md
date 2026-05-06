## Different voltages at 100 mbar 


* Took the data from z = - 10 mm which is 10 mm away from the far electrode 
* This is because at z = 0 mm the electric has turned off and so a lot of the low energy muons stopped at - 3 mm 
* Want to see the energy and time spread of the low energy muons that form so initially looked at z = - 10 mm 
* Separated them into everything below : 1 keV, 500 eV and 200 eV using the bash script shown below 

```bash 
awk '((($4**2)+($5**2)+($6**2))/(2*105.66)) <= 5E-4' Z-10.txt > Z-10_less_500.txt

awk '((($4**2)+($5**2)+($6**2))/(2*105.66)) <= 1E-3' Z-10.txt > Z-10_less_1000.txt

awk '((($4**2)+($5**2)+($6**2))/(2*105.66)) <= 2E-4' Z-10.txt > Z-10_less_200.txt

```
## No E-field 
| Energy range (eV) | Entries | Entries with unique EventID |
| -------- | -------- | ----- |
| 0 - 200 | 2470 | 466 |
| 0 - 500 | 2928 | 685 |
| 0 - 1000 | 3189 | 834 |

<img width="815" height="615" alt="image" src="https://github.com/user-attachments/assets/22f2ab02-cf89-4c68-94d4-1eb834160a89" />

## 0.074 MV/m 

* First is the 2D histograms of energy versus time for each data set on a log log scale 

| Energy range (eV) | Entries | Entries with unique EventID |
| -------- | -------- | ----- |
| 0 - 200 | 24735 | 10694 |
| 0 - 500 | 25991 | 11419 |
| 0 - 1000 | 26269 | 11630 |

### Lego plot 

<img width="623" height="490" alt="image" src="https://github.com/user-attachments/assets/55ac44a2-d039-48bc-93e6-23a2ad23730e" />
<img width="623" height="490" alt="image" src="https://github.com/user-attachments/assets/5ace27ce-741f-42f6-8be7-383f02923fa7" />


### Energy distribution log scale 

<img width="815" height="615" alt="image" src="https://github.com/user-attachments/assets/c9ebe75d-2db7-4b71-bf8f-bbabe6dbea04" />

### 1 keV 
<img width="815" height="615" alt="image" src="https://github.com/user-attachments/assets/f8f9c2cb-a552-4c93-a45b-9bed2480f9c4" />

### 500 eV 

<img width="815" height="615" alt="image" src="https://github.com/user-attachments/assets/cdf1ea6b-73f2-43e6-92b7-3d1b77d6634d" />

### 200 eV

<img width="815" height="615" alt="image" src="https://github.com/user-attachments/assets/ab1aede4-88b7-4d54-b87f-3077b9627b63" />


## 0.08 MV/m 

### Lego plot 
<img width="623" height="490" alt="image" src="https://github.com/user-attachments/assets/8f677fa3-0807-49e7-89a8-6e3bdc2bb46e" />

### 2D histogram 

<img width="815" height="615" alt="image" src="https://github.com/user-attachments/assets/3c4f004c-dd60-4117-86ae-b24525c7ae4e" />

### Energy and time distributions 
<img width="815" height="615" alt="image" src="https://github.com/user-attachments/assets/7b6e96a8-fa55-4472-9a97-21ef71b828b4" />
<img width="815" height="615" alt="image" src="https://github.com/user-attachments/assets/c6e08c01-d99e-4c00-9f29-61baaee19867" />

## 0.09 MV/m 

### Lego plot 

<img width="623" height="490" alt="image" src="https://github.com/user-attachments/assets/6b14cc38-244e-4eee-8c3c-d170f360183b" />

### 2D histogram 

<img width="815" height="615" alt="image" src="https://github.com/user-attachments/assets/3dab04e2-44ca-459a-bf52-04700faef248" />

### Energy and time distributions 

<img width="815" height="615" alt="image" src="https://github.com/user-attachments/assets/9d13c6cd-470e-4835-8961-d74b71ed08cd" />
<img width="815" height="615" alt="image" src="https://github.com/user-attachments/assets/c551bbe4-5488-4526-bf5d-8ee029022bb4" />


## 0.1 MV/m 

| Energy range (eV) | Entries | Entries with unique EventID |
| -------- | -------- | ----- |
| 0 - 200 | 24873 | 11150 |
| 0 - 500 | 30513 | 14864 |
| 0 - 1000 | 30807 | 15100 |

### Lego plot

<img width="623" height="490" alt="image" src="https://github.com/user-attachments/assets/fac71506-b97a-4159-936d-f1f511f94c64" />

<img width="815" height="615" alt="image" src="https://github.com/user-attachments/assets/965edf1c-22e0-4201-9cf5-dbb6e0e646af" />
<img width="815" height="615" alt="image" src="https://github.com/user-attachments/assets/dcedd421-abc0-4ee2-8c10-48db045ee028" />


### 1 keV
<img width="815" height="615" alt="image" src="https://github.com/user-attachments/assets/8c65ae43-2d15-446e-8397-29c65cffd58f" />


### 500 eV

<img width="815" height="615" alt="image" src="https://github.com/user-attachments/assets/ea7a73b6-4a01-4832-951c-f40715d42acd" />

### 200 eV 

<img width="815" height="615" alt="image" src="https://github.com/user-attachments/assets/2e443a62-8c94-450c-b002-6d06d961f8ec" />

