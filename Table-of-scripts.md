## Python scripts 

These are the main python scripts used throughout the wiki, for the optimiser codes in the python folder there is multiple files that optimise over the same parameters and so only one version was left. 

| Script | Function | Related git pages | Final or attempt |
| -------- | -------- | ------ | ---- | 
| [convert_to_BLtrack.py](https://github.com/mhanes03/Simulating-low-energy/blob/main/Python_moving_SRIM_and_G4/convert_to_BLtrack.py) | Converts transmit file from TRIM calculation to a G4Beamline beam file | [How to go between SRIM/TRIM and G4Beamline](https://github.com/mhanes03/Simulating-low-energy/wiki/Making-TRIM.dat-file-and-converting-a-TRANSMIT-file-to-a-BLTrack-file) | $${\color{green}Final}$$ |
| [make_TRIM_file.py](https://github.com/mhanes03/Simulating-low-energy/blob/main/Python_moving_SRIM_and_G4/make_TRIM_file.py) | Creates the TRIM.dat file to put into TRIM to introduce an energy distribution | [How to go between SRIM/TRIM and G4Beamline](https://github.com/mhanes03/Simulating-low-energy/wiki/Making-TRIM.dat-file-and-converting-a-TRANSMIT-file-to-a-BLTrack-file) | $${\color{green}Final}$$ |
| [paschen.py](https://github.com/mhanes03/Simulating-low-energy/tree/main/Paschen_calc) | Calculates breakdown voltage in helium and neon for certain pressure and distance |  [Calculating breakdown voltage](https://github.com/mhanes03/Simulating-low-energy/wiki/Calculating-Paschen-breakdown-voltage)  |  $${\color{green}Final}$$|
| [round.py](https://github.com/mhanes03/Simulating-low-energy/blob/main/miscellaneous/round.py) | Rounds the Paschen factor from optimisation trail file to create the captured efficiency plot where the points are connected |  |  $${\color{green}Final}$$ |
| [number_of_entries.py](https://github.com/mhanes03/Simulating-low-energy/blob/main/miscellaneous/Number_of_entries/number_of_entries.py) | Finds the number of entries from a zntuple |  |  $${\color{green}Final}$$|
| [energy_no_muons.py](https://github.com/mhanes03/Simulating-low-energy/blob/main/miscellaneous/Number_of_entries/energy_no_muon.py)| Finds the mean energy, the number of muons and the mean time for different zntuple values |   |  $${\color{green}Final}$$|
| [find_captured.py](https://github.com/mhanes03/Simulating-low-energy/blob/main/miscellaneous/Number_of_entries/find_captured.py) | Finds the number of muons below an energy value at different z values |  |  $${\color{red}Attempt}$$ |
| [how_many_muons_cell](https://github.com/mhanes03/Simulating-low-energy/blob/main/miscellaneous/Number_of_entries/how_many_muons_cell.py) | Finds the number of muons within an energy range at different z values |  |  $${\color{green}Final}$$|
| [asymmetry.py](http://github.com/mhanes03/Simulating-low-energy/blob/main/Experiment/asymmetry.py) | Finds the asymmetry as a function of time | | 
| [sort_values.py](https://github.com/mhanes03/Simulating-low-energy/blob/main/miscellaneous/match_pz_values/sort_values.py) | Sorts the Pz values before and after a degrader |  | $${\color{green}Final}$$|
| [match_pz_values_50_microns](https://github.com/mhanes03/Simulating-low-energy/blob/main/miscellaneous/match_pz_values/match_pz_values_50_microns.py) | Matches the pz values before and after 50 microns | | $${\color{green}Final}$$|
| [max.py](https://github.com/mhanes03/Simulating-low-energy/blob/main/miscellaneous/Number_of_entries/max.py) | Finds the entry from the optimisation trail with the highest efficiency for each Paschen factor | | $${\color{green}Final}$$|
| [mean.py](https://github.com/mhanes03/Simulating-low-energy/blob/main/miscellaneous/mean.py) | Finds mean energy | | $${\color{green}Final}$$|
| [beamloss_beam.py](https://github.com/mhanes03/Simulating-low-energy/blob/main/Experiment/beamloss_beam/beamloss_beam.py) | Initial attempt to create beam file from beamloss file | |  $${\color{red}Attempt}$$ |
| [beamloss_beam_distr.py](https://github.com/mhanes03/Simulating-low-energy/blob/main/Experiment/beamloss_beam/beamloss_beam_distr.py) | Initial attempt to create the beam from beamloss files and introducing an x and y distribution | | $${\color{red}Attempt}$$ |
| [beamloss_beam_leave_x_y.py](https://github.com/mhanes03/Simulating-low-energy/blob/main/Experiment/beamloss_beam/beamloss_beam_leave_x_y.py) | Initial attempt to create beam file from beamloss file | |  $${\color{red}Attempt}$$ |
| [beamloss_beam_leave_x_y_reverse.py](https://github.com/mhanes03/Simulating-low-energy/blob/main/Experiment/beamloss_beam/beamloss_beam_leave_x_y_reverse.py) | | |  $${\color{red}Attempt}$$ |
| [make_beam__file.py](https://github.com/mhanes03/Simulating-low-energy/blob/main/Experiment/beamloss_beam/make_beam__file.py) | Makes beam file from beamloss file without introducing an x and y distribution | | $${\color{green}Final}$$|
| [make_beam__file_distr.py](https://github.com/mhanes03/Simulating-low-energy/blob/main/Experiment/beamloss_beam/make_beam__file_distr.py) | Makes beam file from beamloss file and introducing a distribution to x and y | | $${\color{green}Final}$$|
| [make_beam__file_rev.py](https://github.com/mhanes03/Simulating-low-energy/blob/main/Experiment/beamloss_beam/make_beam__file_rev.py) | Makes beam file from beamloss file, introduces an x and y distribution for the reverse field | | $${\color{green}Final}$$|
| [optimise_volts.py](https://github.com/mhanes03/Simulating-low-energy/blob/main/Python_optimisers/Optimise_voltage/optimise_volts.py) | Differential evolution optimiser for a constant density of helium for voltage across the cell | | $${\color{green}Final}$$|
| [optimise_volts_density.py](https://github.com/mhanes03/Simulating-low-energy/blob/main/Python_optimisers/optimise_volts_density/optimise_volts_density.py) | Differential evolution optimiser for voltage and density of helium | | $${\color{green}Final}$$|
| [optimise_timing_pressure.py](https://github.com/mhanes03/Simulating-low-energy/blob/main/Python_optimisers/Optimise_pulsed_fields/optimise_timing_pressure.py) | Differential evolution optimiser for timing of pulsed fields and the pressure of the helium gas | |  $${\color{green}Final}$$|
| [optimise_timings_pusled.py](https://github.com/mhanes03/Simulating-low-energy/blob/main/Python_optimisers/Optimise_pulsed_fields/optimise_timings_pusled.py) | Differential evolution optimiser for timing of pulsed fields | | $${\color{green}Final}$$|
| [optimise_timings_pusled_mag.py](https://github.com/mhanes03/Simulating-low-energy/blob/main/Python_optimisers/Optimise_pulsed_fields/optimise_timings_pusled_mag.py) | Differential evolution optimiser for timing of pulsed fields and magnitude of electric fields of the positive and negative electric fields | |  $${\color{green}Final}$$|

## Bash scripts 

| Script | Function | Related git pages | Final or attempt |
| -------- | -------- | ------ | ---- |
| [sort_time.sh](https://github.com/mhanes03/Simulating-low-energy/blob/main/Awk_scripts/sort_time.sh) | Takes the timentuple and separates the entries by the particular time in the script | [Awk MVP](https://github.com/mhanes03/Simulating-low-energy/wiki/Awk-MVP) | $${\color{green}Final}$$|
| [remove_le_positrons](https://github.com/mhanes03/Simulating-low-energy/blob/main/Experiment/Bash/remove_le_positrons.sh) | Removes the positrons detected on the virtual detector with an initial energy of less than 26 MeV | [How the experiment was simulated](https://github.com/mhanes03/Simulating-low-energy/wiki/How-the-experiment-was-simulated) | $${\color{green}Final}$$|
| [copy_files.sh](https://github.com/mhanes03/Simulating-low-energy/blob/main/Python_optimisers/copy_files.sh) | Copies the beam, input and fieldmap file for the optimiser python script | * [Optimise only voltage](https://github.com/mhanes03/Simulating-low-energy/wiki/Optimising-only-voltage) * [Optimise voltage and density](https://github.com/mhanes03/Simulating-low-energy/wiki/Optimising-voltage-and-density) | $${\color{green}Final}$$|
| [convert_beam_file.sh](https://github.com/mhanes03/Simulating-low-energy/blob/main/Python_moving_SRIM_and_G4/convert_beam_file.sh) | Prepares the TRANSMIT file for producing the beam file | [How to go between SRIM/TRIM and G4Beamline](https://github.com/mhanes03/Simulating-low-energy/wiki/Making-TRIM.dat-file-and-converting-a-TRANSMIT-file-to-a-BLTrack-file) | $${\color{green}Final}$$|



