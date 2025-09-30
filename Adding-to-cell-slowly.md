# Beam and vacuum cell 
To understand what each component of the gas cell does to the muons as they enter the system will be adding each component after the other, and so the first run will be a cell with no helium and no magnetic field, so this will just be the beam passing through a vacuum to see how the plots look when nothing is being done to it. 

First shown is the x versus y gif as a function of z through the gas cell, as the muons move through the cell the more the muons move apart from one another. This demonstrates the impact of removing the magnetic field from the system, as it no longer focuses the muons through the cell. After 100 mm the muons start to significantly move away from one another, with the radius of the beam exceeding the initial radius of approximately 40 mm. The energy versus time and the Px versus Py plot demonstrate the same effect on the beam, as for both they remain constant for the whole simulation, this is because there is nothing acting on the muons to cause them to lose or gain energy within the cell and so them remain the same for the duration.

![x_y_two](https://github.com/user-attachments/assets/480652e2-5f9b-44e7-90f0-e19a8537bd49)

![energy_v_time_log](https://github.com/user-attachments/assets/3ae22bde-7a13-4488-9a17-96ee429a3a42)
![px_py_one](https://github.com/user-attachments/assets/6c2ad66e-32a8-4d48-924d-de36dfda022f)



## Beam 
The plots below demonstrate the time distribution of the beam used in the simulations, and the x versus y and Px versus Py plots. From below it is clear that most muons arrive between 750 and 800 ns and that the time distribution is normal. The x versus y plot shows that the beam has a radius of approximately 60 mm. The Px versus Py plot shows that the x and y components of the beam are concentrated mostly between -5 and 5 MeV/c. 


<img width="403" height="284" alt="time_distr_beam" src="https://github.com/user-attachments/assets/55a7af2a-ffdc-46bb-99f3-d76802369625" />
<img width="409" height="284" alt="x_y_beam" src="https://github.com/user-attachments/assets/8dae315c-34b4-49d3-b9c8-36b020f01aa8" />
<img width="404" height="281" alt="px_py_beam" src="https://github.com/user-attachments/assets/d8d265d2-ae41-4c59-8ab8-02af35790d74" />




# Cell and magnetic field 
The next plots are for the cell when a magnetic field was reintroduced, from the x versus y plots it is clear that the magnetic field was necessary to focus the beam and keep them from moving from one another. The magnetic field has also focussed the beam to an approximately constant radius that means it remains in the cell. The radius of the cell used was 40 mm and the beam has a radius between 30 and 35 mm as it appears to move in and out, this seems to be due to the magnetic field as it was not seen in the pressure x versus y plots. The Px versus Py plot unlike the no magnetic field appears to move in a circular orbit this is due to the solenoidal field applied to the cell. 

![x_y_two](https://github.com/user-attachments/assets/dd9c9be5-eb55-4311-a9db-ea0a799496d6)
![px_py_one](https://github.com/user-attachments/assets/89cea55d-4037-409f-b52b-3515012b8f7d)
 

The energy versus time gif shown below demonstrates that the magnetic field does not impact the energy of the muons, as expected, and the energy remains constant through the simulation. 

![energy_v_time_log](https://github.com/user-attachments/assets/762a04b5-1059-478f-90d1-9f3f70ee5302)


# Cell and electric field 
The following plots were created by running the same electric fields that were sampled before 0.1, 1.445 and 28.891 M V/m. The electric was put over the full cell to show how the electric field impacted the energy of the muons as they passed through the cell. This cell still had no helium and so was just a vacuum. 

## E = 0.1 M V/m
For this electric field the average momentum versus z plot demonstrated that there was a small increase in the average momentum, this increase was very small of approximately 0.45 MeV/c over the 1000 mm cell. This increase in energy is seen slightly in the energy versus time plot as the muons move a small amount up to a higher energy. The Px versus Py gif demonstrates that the electric field did not impact the x and y components of the momentum as expected, as it was only acting in the z direction, meaning the increase in energy was the increase in the z component of the momentum. 

<img width="415" height="285" alt="average_mom_e_0 1" src="https://github.com/user-attachments/assets/107ccd28-a63f-47e6-9447-8783f4fffcf0" />

![energy_v_time_log](https://github.com/user-attachments/assets/dbdc5464-0e0e-4fd4-88dc-9b25f5929439)


![px_py_one](https://github.com/user-attachments/assets/1dc2f6b3-faf1-4b7a-8d45-eef2d74a12e1)

## E = 1.445 M V/m
The average momentum for an electric field of 1.445 MV/m increased more than for 0.1 M V/m, increasing by approximately 5 MeV/c this is as expected as the electric field is one order of magnitude larger. This energy increase is more apparent in the energy versus time plot. The x and y components of the momentum plot still remains constant further showing that the electric field does not affect them as it acts in the x direction. 

<img width="433" height="284" alt="average_mom_e_1 4" src="https://github.com/user-attachments/assets/d92bd045-de30-4f38-824e-da0d11d5d041" />

![energy_v_time_log](https://github.com/user-attachments/assets/0e4f66d8-3265-4bf5-8593-da49d377630d)

![px_py_one](https://github.com/user-attachments/assets/d28f25d6-120d-441e-bb7a-1530572000c1)

## E = 28.891 M V/m
The increase in average momentum for this electric is higher than the other electric fields sampled increasing by approximately 60 MeV/c, this further shows the expected behaviour as it one order of magnitude larger than 1.445 M V/m electric field applied. The energy versus time gif shows how the energy increases more for this voltage. 

![px_py_one](https://github.com/user-attachments/assets/019b1115-8892-4f99-bc0d-ee288e13de16)

![energy_v_time_log](https://github.com/user-attachments/assets/09f8504f-3a6b-412a-a4d0-807b92ae5c8e)


<img width="423" height="288" alt="average_mom_e_28" src="https://github.com/user-attachments/assets/1ac3bc26-c953-4662-8f9c-1ab52fa8500e" />




# Cell and helium

## Pressure = 60 mbar 

<img width="426" height="290" alt="avg_mom_helium_60" src="https://github.com/user-attachments/assets/4407dc76-922d-4365-be3b-21ad8b659dba" />

![energy_v_time_log](https://github.com/user-attachments/assets/9dff320f-a1ab-43fa-a162-806a39e02800)

![x_y_two](https://github.com/user-attachments/assets/6baac268-6d47-4e50-a8f5-3ea2ec87051b)

![px_py_one](https://github.com/user-attachments/assets/95699331-5c9d-4d73-b252-823d28a11bb3)


## Pressure = 1000 mbar 

<img width="417" height="278" alt="avg_mom_helium_1000" src="https://github.com/user-attachments/assets/d61a4c85-e44f-4b15-bb00-6256df624bc7" />


![energy_v_time_log](https://github.com/user-attachments/assets/18060f39-d410-48fd-8643-08b14cb531f3)

![x_y_one](https://github.com/user-attachments/assets/24eb6ea3-9451-4e6f-ae01-3c3826b33aae)
![px_py_one](https://github.com/user-attachments/assets/b7a4530f-2689-4230-8e89-349dc6c8fc08)



# Cell and degrader 



# Cell, helium and degrader 

# Cell, helium and electric field 

# Cell, helium, electric field, degrader 


