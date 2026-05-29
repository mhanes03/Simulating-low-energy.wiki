## Method used to simulate the experiment 

1. Run input file using muCool physics list only tracking the muons but with decay and spin tracking turned on 
2. Run python script to use the beamlossntuple to produce the beam file. In the script the entries with NaN values are removed and the entries with a z value outside the cell is moved back to where it should be. This is dependent on whether have simulated the forward or backward field. 
3. Run the beam file created with high energy BERT physics list and track positrons this time. No electric field is simulated because do not want to move the muons because is meant to be stopped. 
