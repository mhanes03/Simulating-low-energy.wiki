# New asymmetry plots 

## 0.125 MV/m changing the x and y positions of the muons that left the cell 

### Why introduce an x and y distribution?

<img width="749" height="563" alt="image" src="https://github.com/user-attachments/assets/6b3d2772-e97c-4949-9176-a4cddfd01214" />
<img width="749" height="563" alt="image" src="https://github.com/user-attachments/assets/73b014cd-edd7-4690-85cb-58292d8f5554" />

Outside the cell the muons that had survived to 150 mm shown above start to spread out in x and y, shown by the plot of x and y positions for all the muons that had a z value greater than 143 mm in the beamlossntuple. 

<img width="650" height="442" alt="image" src="https://github.com/user-attachments/assets/8621c76f-8c09-481b-ac62-0f6722980249" />
<img width="749" height="563" alt="image" src="https://github.com/user-attachments/assets/4c92a742-899b-49cd-9e0d-894c218c5179" />
<img width="749" height="563" alt="image" src="https://github.com/user-attachments/assets/cafb1ab5-1ad4-44f5-b2be-273fb4a13907" />

To check that these are the low energy muons that muCool doesn't allow to stop plotted the 2d histogram of energy versus time for 140 mm and 150 mm, by 150 mm everything should have stopped in the lead. First plot has range of everything below 1 keV and the next has everything between 1 keV and 5 MeV 

### z = 140 mm 

Can see at 140 mm that there are muons with high energy as expected and then a bunch of low energy muons arriving much later.

<img width="749" height="563" alt="image" src="https://github.com/user-attachments/assets/2bc33146-510b-4b4d-8fa1-99792a3d3f4e" />
<img width="749" height="563" alt="image" src="https://github.com/user-attachments/assets/8e423d24-4f0f-4e6f-856b-68134568cac8" />

### z = 150 mm 

But at 150 mm the high energy muons have disappeared and the low energy muons are persisting 

<img width="749" height="563" alt="image" src="https://github.com/user-attachments/assets/42e913af-91f1-42e2-b51a-6ed5c19e82b1" />
<img width="749" height="563" alt="image" src="https://github.com/user-attachments/assets/aaf0d48e-e042-440f-a437-8c1fbe7d7feb" />

### Asymmetry plot 

* Has lead on the cell 

<img width="787" height="806" alt="image" src="https://github.com/user-attachments/assets/07ea8c21-5ad0-4a16-870c-9febe03ef46d" />

## No x and y distribution 

* Has lead on the cell

<img width="787" height="806" alt="image" src="https://github.com/user-attachments/assets/544bb0b9-79a7-4772-a49f-ff75f5baba06" />

## Running both no E-field and E-field with no lead 

* Only lead at the end to stop the beam
<img width="787" height="806" alt="image" src="https://github.com/user-attachments/assets/647d571b-27b2-4b08-ac58-6e3cea091145" />


## Adding brass to front of the virtual detectors 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/765f826c-e15c-440f-8dc9-2ed42379e478" />

## 0.125 MV/m and no E-field 

* Adding the brass has increased the asymmetry for both from ~ 0.5 to ~ 0.7 
* When limiting the histogram range shown in the first figure there is little difference, for the lower number of bins there is an increase in asymmetry in the first 750 ns. The asymmetries after this are very similar, not sure if now with the brass the system needs lead to stop positrons. 

<img width="787" height="806" alt="image" src="https://github.com/user-attachments/assets/13e13aa9-b572-4c42-a797-d3c8ced4ff10" />
<img width="787" height="806" alt="image" src="https://github.com/user-attachments/assets/5440c43c-6878-479f-881a-b90cc99ed9ed" />

## Reverse 0.125 MV/m and no E-field 
<img width="787" height="806" alt="image" src="https://github.com/user-attachments/assets/999b6fd5-ece3-4b02-a480-8d9f47668390" />
<img width="787" height="806" alt="image" src="https://github.com/user-attachments/assets/0a2ac520-ac63-46e6-93b9-b88aada6d41e" />


## Lead on the front of the cell 
<img width="787" height="806" alt="image" src="https://github.com/user-attachments/assets/7915debc-7658-4191-8d74-7b2420a8e667" />
<img width="787" height="806" alt="image" src="https://github.com/user-attachments/assets/1a42e77b-5a5d-4754-be90-8b2a053202ad" />
<img width="787" height="806" alt="image" src="https://github.com/user-attachments/assets/b8837b3b-63ed-42f8-9b46-fbba2699e516" />


## New setup 

* Instead of using gas cell, plan is to fill HiFi with helium and have a degrader and electrodes placed in the instrument 
* Image of the set up is shown below 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/838b259b-27c2-4363-ae7f-022f50ae4e8d" />

## Initial simulations

<img width="978" height="438" alt="image" src="https://github.com/user-attachments/assets/df928e7d-422f-4635-8121-95e30f425d39" />

## With spin tracking and a polarised muon beam 

* Didn't polarise the initial muon beam and the decay was without spin so it was harder to see how it was changing 
* Asymmetry is now more negative and seems to just be decreasing
* Looking at the output files think that some muons had high energy when added to the beamlossntuple and so are able to get through the degraders and so aren't decaying in the right place

<img width="787" height="806" alt="image" src="https://github.com/user-attachments/assets/0004e668-5606-4de4-9d09-289dd2ff1f3a" />
<img width="787" height="806" alt="image" src="https://github.com/user-attachments/assets/7fefbdbe-dce7-486a-8edf-8c264074a547" />
<img width="787" height="806" alt="image" src="https://github.com/user-attachments/assets/d3a90624-2421-4c99-817f-2da0ac748bb8" />

## Newer layout 

* New layout where the zero electrode is added to the outside the cylinder around the electrode 
* There is 40 mm between the two electrodes, and so this the distance over which the low energy bunch have to form 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/90d3aa40-47fb-4b39-b66d-6ab9ba5c5fff" />


<img width="650" height="317" alt="image" src="https://github.com/user-attachments/assets/d0e5a502-6a53-4374-a373-87b10ed6e458" />
<img width="650" height="317" alt="image" src="https://github.com/user-attachments/assets/74cc8fc3-ae1c-4ca6-81d1-43fd82d22781" />

<img width="650" height="317" alt="image" src="https://github.com/user-attachments/assets/1844700f-6051-449f-8b1f-ca9e6231160a" />
<img width="650" height="317" alt="image" src="https://github.com/user-attachments/assets/53e3afdc-25f4-45f9-8308-6ef52d9a3dbd" />

## Lower voltages 

<img width="650" height="317" alt="image" src="https://github.com/user-attachments/assets/54c9433b-6c60-4e16-bd90-2b0797b2d8ac" />




## 200 eV equilibrium optimisation 
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/4bc00458-0251-4e86-b2e6-645a739e2e74" />


