# Between 15 and 30 kV/m 

After sampling between 20 and 50 kV/m for $\rho = 8.30 \times 10^{-7} \ g/cm^{2}$ saw that the most muons were retained in the cell between 20 and 30 kV/m and so to check that the optimum value was being used decided to sample between 15 and 30 in steps of one kV/m. This was done using the bash script shown below. 

<details>

<summary>sample_val.sh</summary>


```bash
# !/bin/sh


for electric in $(seq 15 1 30)
do 

   mkdir $electric 
   cd $electric

   cp ../input.g4bl . 

   # prints which thickness the simulation is being run with 
   echo "Running simulation for an E-field =" $electric 'kV/m'

   pwd 

   apptainer run --app g4blmpi ~/g4blmpi_muoncooling_20250821.sif 16 input.g4bl E_field_magnitude=$electric*1e-3 > g4_out.txt

   mkdir zntuples
   mv Z* zntuples

   cd ..

done 

```


</details>


<img width="640" height="480" alt="number_of_muons_zntuples_one_plot_15_20_26_30" src="https://github.com/user-attachments/assets/ee8f8030-3fb0-4df8-9d5b-1ba164474c8f" />


<img width="640" height="480" alt="number_of_muons_zntuples_one_plot_15_to_20" src="https://github.com/user-attachments/assets/7778bcaa-de0a-4b63-88c4-b51a7c526acb" />


<img width="640" height="480" alt="number_of_muons_zntuples_one_plot_20_to_24" src="https://github.com/user-attachments/assets/a45e5cca-9886-4bd7-82e0-73d4a7769e55" />


<img width="640" height="480" alt="number_of_muons_zntuples_one_plot_24_to_30" src="https://github.com/user-attachments/assets/a7255a37-987d-4625-9244-43458f29e5d9" />




