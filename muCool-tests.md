# muCool tests
https://github.com/mhanes03/Simulating-low-energy/tree/main/muCool_tests

To ensure the muCool physics list was working properly before doing simulations ran the tests detailed in : https://code.ihep.ac.cn/yangli/csns-g4beamline/-/wikis/Install-and-run#run-g4beamline-example 

## Producing stopping power of muons plot
The first step was to plot the stopping of the surface muons in the helium gas using the data files, and this produced the plot shown below. This could then be used to confirm the equilibrium energy peak values in the next step for each of the stopping powers.

<img width="1002" height="608" alt="stopping_power_he_muons" src="https://github.com/user-attachments/assets/6686cab6-68c1-414a-aa29-183b98a943e0" />

## Sampling different stopping powers

The next step was then to run the input file in the wiki linked above, and shown below, for stopping powers between 20 and 45 MeV cm^2/g in steps of 5 MeV cm^2/g. Then plot the energy distributions for each stopping and compare the equilibrium energy peak to that expected from the stopping power plot above, and compare to the energy distributions produced by Yang li shown below.

<details>
<summary>stop_sfmu.g4bl</summary>

```
g4ui when=1 "/process/em/lowestMuHadEnergy 0.0 eV"
g4ui when=1 "/process/em/lowestElectronEnergy 0.0 eV"
g4ui when=4 "/vis/viewer/set/background 1 1 1"

param eventTimeLimit=60*60*100 epsMax=1e-3

param -unset GasL=300 Pressure=20
param GasR=$GasL/2.

param MHe=4.002602
# Gas constant cm3*atm/K/mol
param R=82.056
param -unset Temp=300
# mbar to atm
param Pre=$Pressure/1013.25

param rho=$MHe*$Pre/$R/$Temp

param histoFile=/home/G4blTest/ot/test_stop_sfmu_$Pressure,$Temp,$GasL 

#physics FTFP_BERT_EMZ
physics muCool list=0 maxTime=1e+9
trackcuts keep=mu+ maxTime=1e+9

trace nTrace=1e+3 oneNTuple=1 require=(PDGid==-13) format=root

param P=29.8
beam gaussian beamZ=-$GasL sigmaX=0. sigmaY=0. meanMomentum=$P sigmaP=0.*$P nEvents=1e+3 particle=mu+

fieldexpr BF radius=$GasR length=$GasL Bz=-5
place BF z=-$GasL front=1

material He A=$MHe Z=2 state=g pressure=$Pre density=$rho
tubs Target outerRadius=$GasR length=$GasL material=He color=0,1,0,0.5 
place Target z=-$GasL front=1

tubs GasCell innerRadius=$GasR outerRadius=$GasR+1 length=$GasL color=invisible kill=1 
place GasCell z=-$GasL front=1

virtualdetector KDet radius=$GasR*2 color=invisible kill=1
place KDet z=-$GasL-1 front=1 rename=KDet# 
place KDet z=0 front=1 rename=KDet#

```



</details>

<img width="442" height="659" alt="energy_distr_yangli" src="https://github.com/user-attachments/assets/41f5160a-9629-48de-87b7-37763264fbbe" />

The plots below show those produced when running the input file above for the different stopping powers, the captions of the plots relate to the stopping power sampled in MeV cm^2/g. The bash scripts used to run and produce the graphs are shown below along with the gpl script used to plot in gnuplot.

<details>
<summary>vary_sp.sh</summary>


```bash
# !/bin/bash

for sp in $(seq 20 5 45)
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


<details>
<summary>stp_analysis.sh</summary>

```bash
# !/bin/bash

for sp in $(seq 20 5 45)
do

    # moves into the directory for stopping power being sampled
    cd $sp

    # prints the current working directory
    pwd 

    # prints which radiusthe simulation is being run with 
    echo "Running analysis for stopping power = "$sp 

    gnuplot kinetic_energy.gpl

    # move to previous directory
    cd ..
done
```



</details>

<details>
<summary>kinetic_energy.gpl</summary>

```
# Load styles
load "../../gpls/nature.journal"
load "../../gpls/bluegold-sl.colour"

set term pdfcairo

set mxtics 5
set xtics add (-3,-2,-1,0,1,2,3)

set format x "%.1f"
set format x "10^{%.0f}"

set xlabel 'Energy (eV)' 
set ylabel 'Events'

set output 'kinetic_energy_bars.pdf'

p[0.01:1000][] 'tntp.txt' u (((($4)**2+($5)**2+($6)**2)/(2*105.66))*1e6) bins=150 binwidth=0.001 w boxes notitle 

set output 'kinetic_energy_bars.pdf'

p[-2:3] 'tntp.txt' u (log10((((($4)**2+($5)**2+($6)**2)/(2*105.66))*1e6))) bins=25 binwidth=0.05 w boxes notitle

set output 'kinetic_energy_lines.pdf'

p[-2:3] 'tntp.txt' u (log10((((($4)**2+($5)**2+($6)**2)/(2*105.66))*1e6))) bins=25 binwidth=0.05 w l notitle


exit
```



</details>

<img width="1002" height="250" alt="energy_distr_20_30" src="https://github.com/user-attachments/assets/280ceef4-cf5d-41fb-bcf4-e5718c92a3fe" />

<img width="1002" height="250" alt="energy_distr_35_45" src="https://github.com/user-attachments/assets/ad50df1d-5f9c-4ab1-a75b-d86c79b5c44f" />
