# Awk function

Awk has a lot of functions but it was mainly used to extract certain values from an output file and put it into a new file, this helps when analysing data and making sure certain muons are separated from the others. It was also used because timentuples in G4Beamline are outputted together in one file and cannot be separated into their respective times in the input file like zntuples. 

## Separating by energy 

To get an output file of the muons at different z values below a certain energy the command shown below was used, it can easily be changed for comparing any desired value in an output file. The values used for the energy correspond to how the G4Beamline files are formatted. This could be done using python too by using pandas but was done this way because it was easier to plot in gnuplot using a separate output file. 

```bash

awk '((($4**2)+($5**2)+($6**2))/(2*105.66)) <= 5E-4' Z-10.txt > Z-10_less_500.txt

```

## Making time files 

The script below creates a folder for the time files and then sorts the lines in the output file by using the dimensions of the gas cell to make sure the muons are in the right place and then a for loop is used to create each of the time files. 

```bash

mkdir tntuples

cp time_output.txt tntuples

cd tntuples 

# Checks that the muons are in the gas cell 
awk '$1**2+$2**2 <= 10**2 && $3 >= 0 && $3 <= 1000' time_output.txt > in_cell_times.txt

# Sorts the muons into order 
sort -k 7n in_cell_times.txt > in_cell_times_sorted.txt


# Loop to create the files for certain times 
for i in $(seq 0 10 2000)
do 
	awk '$7 == '$i in_cell_times_sorted.txt > T$i.txt 

done 


```


