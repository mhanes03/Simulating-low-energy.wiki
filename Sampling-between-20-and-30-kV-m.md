# Between 15 and 30 kV/m 

After sampling between 20 and 50 kV/m for $\rho = 8.30 \times 10^{-7} \ g/cm^{3}$ saw that the most muons were retained in the cell for 20 and 30 kV/m and so to check that the optimum value was being used decided to sample between 15 and 30 in steps of one kV/m. This was done using the bash script shown below. 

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


Below shows the plot of the percent of muons at each z position for electric field values 15, 20, 26 and 30 kV/m when the average values were calculated for 25 kV/m it produced not a number for each z position, not clear why. The plot below shows that the most muons are kept in the cell for 15 kV/m for the first 600 mm of the cell but this quickly drops to the lowest number of muons kept in the cell for each of the field values sampled, dropping close to 10 % remaining by the end of the cell - 1000 mm. As the field increases the number of muons for the first 600 mm decreases, for 20 and 26 kV/m the percent of muons kept remains constant for most of the cell, starting to drop for 20 kV/m at about 900 mm but remains constant for 26 kV/m for the whole 1000 mm. For 30 kV/m the percent of muons steadily decreases at a constant rate for the whole cell keeping less than 20 and 26 kV/m but more than 15 kV/m. This suggests that 15 kV/m is too low as the percent of muons can change rapidly whereas 20 and 26 kV/m appear to be more stable conditions for the cell, and that 30 kV/m is too high as it leads to a steady decrease. 

<img width="640" height="480" alt="number_of_muons_zntuples_one_plot_15_20_26_30" src="https://github.com/user-attachments/assets/ee8f8030-3fb0-4df8-9d5b-1ba164474c8f" />

To confirm that what was seen above is the correct trend plotted between 15 to 20 kV/m to see if the sharp decrease in percent lessened as the field was increased. From below can see that the percent of muons is kept constant for larger part of the cell as the field is increased. 

<img width="640" height="480" alt="number_of_muons_zntuples_one_plot_15_to_20" src="https://github.com/user-attachments/assets/7778bcaa-de0a-4b63-88c4-b51a7c526acb" />

The plot below shows that as the field was increased to 24 kV/m the dip at the end of the line reduces and looks as though the percent of muons kept in the cell is constant. The higher field does mean that the constant percent of muons kept in the cell is lower than the lower field strengths for the first 900 mm of the cell. 

<img width="640" height="480" alt="number_of_muons_zntuples_one_plot_20_to_24" src="https://github.com/user-attachments/assets/a45e5cca-9886-4bd7-82e0-73d4a7769e55" />

To see the higher electric field strengths plotted between 24 and 30 kV/m and as the field increases the gradient steepens and so more muons are lost as the field is increased. The percent of muons kept for 24 kV/m being approximately 60 % but for 30 kV/m is close to 25 %. 

<img width="640" height="480" alt="number_of_muons_zntuples_one_plot_24_to_30" src="https://github.com/user-attachments/assets/a7255a37-987d-4625-9244-43458f29e5d9" />


# Energy versus time 

## E = 15 kV/m

![energy_v_time_log](https://github.com/user-attachments/assets/a10dcb09-fc83-4528-ad13-c805faf0878e)


## E = 20 kV/m

![energy_v_time_log](https://github.com/user-attachments/assets/007099f2-9807-419c-9d71-597bcf77bc89)


## E = 23 kV/m

![energy_v_time_log](https://github.com/user-attachments/assets/4c8f1241-e75f-421d-be94-e783cdc4da1c)


## E = 24 kV/m 

![energy_v_time_log](https://github.com/user-attachments/assets/5bfdb758-2c4e-479f-9654-8ab4e9482179)


## E = 26 kV/m 

![energy_v_time_log](https://github.com/user-attachments/assets/33d80358-d2eb-4229-a00f-88a5bc60cec9)


## E = 30 kV/m 

![energy_v_time_log](https://github.com/user-attachments/assets/e6dd63fc-c548-4637-96ef-b49ed4da3d46)


