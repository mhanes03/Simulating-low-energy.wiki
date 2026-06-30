## Making TRIM.dat file 

* To have multiple energies put into TRIM need to use a TRIM.dat file when running the code 
* This file allows you to put up to 9999 entries into TRIM at various positions, angles and energies explained in http://www.srim.org/SRIM/SRIM%2008.pdf 

To create a TRIM.dat file of a beam of muons with 2 % energy spread used the python script shown below, haven't set any distribution in the x and y values but can be added the same way that the energy distribution was added, though this energy distribution was only in one direction (x) as this is the depth axis in TRIM. To do this in the TRIM.dat file would need to use a distribution of incoming angles. 

<details>

<summary>make_trim_file.py</summary>


```python
import numpy as np 

# for the gaussian distribution, energy in eV
mean = 4E6
sigma = 0.02*4E6
samples = 10000

# For the TRIM.dat file column to specify hydrogen
atom_number = 1

# depth values
X = 0 
Y = 0 
Z = 0 

# cosx,y and z for atom direction 
x_direction = 1
y_direction = 0 
z_direction = 0 

# creates gaussian 
gauss = np.random.normal(mean, sigma, samples)

open('TRIM.dat', 'x')

for event_name in range(1, samples, 1):

	with open('TRIM.dat', 'a') as f:
		f.write('H    ' + ' ' + str(atom_number) + ' ' + str(int(gauss[event_name])) + ' ' + str(X) + ' ' + str(Y) + ' ' + str(Z) + ' ' + str(x_direction) +  ' ' + str(y_direction) + ' ' + str(z_direction) + '\r\n')

f.close()

```


</details>

## Converting to BLTrack file 

* To run the results from TRIM into g4beamline need to convert the TRANSMIT file into a beam file, to do this wrote the python script shown below
* Before feeding the transmit file through the python script must use the terminal command shown below because need to remove the first column because this a string and if left in makes the script crash. This commands removes the first column and removes the empty space that is left after removing the column. 

```

awk '{OFS=" " ; $1=""; gsub(/[[:space:]]+/, " "); print $0}' TRANSMIT.txt > new_TRANSMIT.txt

``` 

<details>


<summary>convert_beam_file.sh</summary>


```bash

awk '{OFS=" " ; $1=""; gsub(/[[:space:]]+/, " "); print $0}' TRANSMIT.txt > new_TRANSMIT.txt

python3 ~/python/convert_to_BLTtrack.py

```


</details>

<details>

<summary>convert_to_BLTtrack.py</summary>


```python
import numpy as np 

# for the gaussian distribution for time, in ns 
mean = 100
sigma = 0.02*100

# rest mass of muon 
m = 105.66

# g4 variables 
PDGID = -13 
TRACKID = 0
Parent = 0 
weight = 1

file = 'new_TRANSMIT.txt'

ion_num,atomic_num,E_k,x,y,z,cosine_x,cosine_y,cosine_z= np.loadtxt(file, unpack=True, skiprows=12)

# length of the file to determine number of samples 
samples = len(x)
time = np.random.normal(mean, sigma, samples)

# convert units 

# Angstrom to mm 
x = x*1E-7
y = y*1E-7
z = z*1E-7

# eV to MeV
E_k = E_k*1E-6

with open('beam.txt', 'a') as f:
		f.write('#x' + ' ' + 'y' + ' ' + 'z' + ' ' + 'Px' + ' ' + 'Py' + ' ' + 'Pz' + ' ' + 't' +  ' ' + 'PDGid' + ' ' + 'EventNum' + ' ' + 'TRACKID' + ' ' + 'Parent' + ' ' + 'Weight' + '\r\n')

f.close()

for i in range(1, samples, 1):

	with open('beam.txt', 'a') as f:
		f.write(str(z[i]) + ' ' + str(y[i]) + ' ' + str(x[i]) + ' ' + str((np.sqrt((m+E_k[i])**2 - m**2))*cosine_z[i]) + ' ' + str((np.sqrt((m+E_k[i])**2 - m**2))*cosine_y[i]) + ' ' + str((np.sqrt((m+E_k[i])**2 - m**2))*cosine_x[i]) + ' ' + str(time[i]) +  ' ' + str(PDGID) + ' ' + str(i) + ' ' + str(TRACKID) + ' ' + str(Parent)+ ' ' + str(weight) + '\r\n')

f.close()

```


</details>

