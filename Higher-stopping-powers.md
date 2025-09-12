# Sampling higher stopping powers 
https://github.com/mhanes03/Simulating-low-energy/tree/main/muCool_tests/stp_45_110

Will be sampling higher stopping powers to see how the energy distributions change it is increased, the stopping power will be sampled up to 110 MeV cm^2/g from 45 MeV cm^2/g in steps of 5 MeV cm^2/g. The bash script used to carry this out is shown below. 

<details>
<summary>vary_sp.sh</summary>

```bash
# !/bin/bash

for sp in $(seq 45 5 110)
do

    # makes directory for stopping power
    mkdir $sp

    # moves into the directory for stopping power being sampled
    cd $sp

    # coping the input file into the directory corresponds to stopping power being run
    cp ../muon_drift_He_test.g4bl .

    # prints the current working directory
    pwd 

    # prints which radiusthe simulation is being run with 
    echo "Running simulation for stopping power = "$sp 

    # runs simulation in the correct radius directory
    apptainer run --app g4blmpi ~/g4blmpi_muoncooling_20250821.sif 16 muon_drift_He_test.g4bl stp=$sp > g4_out

    # move to previous directory
    cd ..
done
```



</details>



<img width="1131" height="639" alt="energy_distr_45_70" src="https://github.com/user-attachments/assets/6883c11a-3d4e-4144-ad19-241bb5c6a50e" />
<img width="1102" height="643" alt="energy_distr_75_100" src="https://github.com/user-attachments/assets/3a8f6993-3527-4e5f-8a17-c7abeec3785e" />
<img width="1122" height="317" alt="energy_distr_105_110" src="https://github.com/user-attachments/assets/33c6a544-f952-448b-87a3-a5584f9d11f2" />