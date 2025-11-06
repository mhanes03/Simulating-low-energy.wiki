# Different cooling cells 
 
## Momentum before and after the degraders 

The plots shown below show the momentum before the degrader on the y axis and the momentum after on the x axis, with each point corresponding to a particular muon kept track using the event ID. To create the plots first needed to extract the event IDs of each muon and their corresponding momentum value. This was carried using the bash script below that utilised the command awk.

<details>

<summary>sort_by_event_id.sh</summary>

```bash

for event_id in $(seq 1 1 10000)
do 
	awk -v id=$event_id '{if ($9 == id) print $9,$6} ' Z100.txt >> pz_before_and_after_100.txt
	awk -v id=$event_id '{if ($9 == id) print $9,$6} ' Z120.txt >> pz_before_and_after_120.txt


done


for event_id in $(seq 1 1 10000)
do 
	awk -v id=$event_id '{if ($9 == id) print $9,$6} ' Z210.txt >> pz_before_and_after_210.txt
	awk -v id=$event_id '{if ($9 == id) print $9,$6} ' Z220.txt >> pz_before_and_after_220.txt


done

```


</details>

Then to sort the values in these files into the format needed for plotting, decided to remove the duplicates and keep the first momentum value that had the earliest time, because wanted to see what the impact of the degrader was to the muon initially. This was done by running the command shown below in the snippet 

```bash
uniq -w 3 file.txt > file.txt
``` 

Then python was used to sort the files to match the IDs and their before and after momentum values 

<details>

<summary>match_pz_values.py</summary>

```python
import numpy as np 

Event_id_100, Pz_100 = np.loadtxt('pz_before_and_after_210.txt',  unpack=True)
Event_id_120, Pz_120 = np.loadtxt('pz_before_and_after_220.txt',  unpack=True)

#open('pz_before_and_After.txt', 'x')

f = open('pz_before_and_After_50.txt', 'a' )

for event_id in range (1, 10001, 1):

  if event_id != Event_id_120[event_id-1] :
    print('event not equal to array', event_id, Event_id_120[event_id-1])
    if event_id-1 == Event_id_120[event_id-1]:
      print('duplicate event id', event_id-1)

      Event_id_120 = np.delete(Event_id_120, event_id-1)
      Pz_120 = np.delete(Pz_120, event_id-1)

      if event_id-1 != Event_id_120[event_id-1] :
        print('insert', event_id, Event_id_120[event_id-1])
        Event_id_120 = np.insert(Event_id_120, event_id-1, event_id)
        Pz_120 = np.insert(Pz_120, event_id-1, 0)

      elif event_id-1 == Event_id_120[event_id-1]:
        print('duplicate event id', event_id-1)

        Event_id_120 = np.delete(Event_id_120, event_id-1)
        Pz_120 = np.delete(Pz_120, event_id-1)

        if event_id != Event_id_120[event_id-1] :
          print('insert', event_id, Event_id_120[event_id-1])
          Event_id_120 = np.insert(Event_id_120, event_id-1, event_id)
          Pz_120 = np.insert(Pz_120, event_id-1, 0)

        elif event_id == Event_id_120[event_id-1] :
          print(Event_id_120[event_id-1], Pz_120[event_id-1],  'match')

      elif event_id == Event_id_120[event_id-1] :
        print(Event_id_120[event_id-1], Pz_120[event_id-1],  'match')


    else :
      missing_positions = int(Event_id_120[event_id-1]) - event_id

      for insert in range (event_id, missing_positions+event_id, 1):
        print('insert',insert, event_id)
        Event_id_120 = np.insert(Event_id_120, insert-1, insert)
        Pz_120 = np.insert(Pz_120, insert-1, 0)

       # print(Event_id_120[insert-1], Pz_120[insert-1])
        #print(Event_id_120[0:insert+4])

  else :
    print(Event_id_120[event_id-1], Pz_120[event_id-1],  'match')
   # print(Event_id_120[0:event_id])


for event_id in range (1, 10001, 1):

  if event_id != Event_id_100[event_id-1] :
    print('event not equal to array', event_id, Event_id_100[event_id-1])
    if event_id-1 == Event_id_100[event_id-1]:
      print('duplicate event id', event_id-1)
      Event_id_100 = np.delete(Event_id_100, event_id-1)

      Pz_100 = np.delete(Pz_100, event_id-1)

      if event_id != Event_id_100[event_id-1] :
        print('insert', event_id, Event_id_100[event_id-1])
        Event_id_100 = np.insert(Event_id_100, event_id-1, event_id)
        Pz_100 = np.insert(Pz_100, event_id-1, 0)
      elif event_id == Event_id_100[event_id-1] :
        print(Event_id_100[event_id-1], Pz_100[event_id-1],  'match')

    else :
      missing_positions = int(Event_id_100[event_id-1]) - event_id

      for insert in range (event_id, missing_positions+event_id, 1):
        print('insert',insert, event_id)
        Event_id_100 = np.insert(Event_id_100, insert-1, insert)
        Pz_100 = np.insert(Pz_100, insert-1, 0)

       # print(Event_id_120[insert-1], Pz_120[insert-1])
        #print(Event_id_120[0:insert+4])

  else :
    print(Event_id_100[event_id-1], Pz_100[event_id-1],  'match')

for event_id in range (1, 10001, 1):
  f.write(str(event_id) + ' ' + str(Pz_100[event_id-1])+ ' ' + str(event_id) +' ' + str(Pz_120[event_id-1]) + '\n')


f.close()

```


</details>

Then the gpl script shown below was used to create the actual plot

<details>

<summary>momentum_before_and_after.gpl</summary>

```
# Load styles
load "~/gpls/nature.journal"
load "~/gpls/bluegold-sl.colour"

set term pngcairo
set key top right

set xlabel "P'_{z} MeV/c"

set ylabel "P_{z} MeV/c"

set key left

set output 'pz_sorted_120.png'

p[][] 'zntuples/pz_before_and_After_120.txt' u 4:2 notitle

set output 'pz_sorted_50.png'

p[][] 'zntuples/pz_before_and_After_50.txt' u 4:2 notitle

```


</details>

<img width="957" height="237" alt="image" src="https://github.com/user-attachments/assets/a7ed6880-2e9f-487b-82ea-f3996e16feb7" />

### 120 microns 

The plot below corresponds to the 120 micron degrader, that was placed as the second degrader in the cooling cell shown in the diagram above. For this degrader it appears that the muons with momentum below approximately 15 MeV/c all have their momentum close to zero, whereas above the values seem to remain very close to their initial value. With an approximately linear relationship above 20 MeV/c for most muons. This could be because as the momentum decreases the stopping power from the mylar increases, for example for the muons with momentum approximately 15 MeV/c correspond to a stopping power of approximately 30 MeV cm^2/g which means they should lose about 0.5 MeV of energy for 120 microns of mylar and so have momentum values approximately 10 MeV/c. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/21906cdd-e43c-4eaf-a744-3f13f70e4b99" />



### 50 microns 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/8f2ff46d-336d-4e44-b15c-5d2d7f0deac2" />


## Energy versus z as a function of time 

To see the length of the bunch of muons that reach the equilibrium energy plotted the energy versus z as a function of time, shown below for the first 1000 ns. 

![energy_v_z_log](https://github.com/user-attachments/assets/2c68cfbe-8316-40db-acb9-ca0cdbe79057)

### First 100 ns

Below shows the same gif but for the first 100 ns of the simulation starting from 1 ns, and so it misses the muons initially entering the cell between 0 and 1 ns, will need to run the simulation again and sample timentuples from 0 and in smaller steps. 

![energy_v_z_log](https://github.com/user-attachments/assets/854bd8b5-b51b-47fe-ba1f-3aa38230f275)

Plotted the distributions for 50, 60 and 70 ns for all the muons that are less than 1 keV

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/5f862dac-99d8-4dd6-975e-1046a7c0267a" />


### Between 100 and 200 ns

![energy_v_z_log_100_to_200](https://github.com/user-attachments/assets/c52d5b9f-1a5d-4cbd-939f-260a742901f3)


### 10 microns 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/a9b9b40c-dfd0-46fc-8def-79e8ae5853f9" />


## 100 microns instead of 120 microns 


| Thickness of second degrader (microns) | Energy range | Number of entries in file |
| --------------------------------------- | ------------ | ------------------------- |
| 100 | E < 1 keV | 3966 |
| 100 | E < 50 keV | 4094 |
| 100 | E > 50 keV | 3750 |

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/55235211-14d5-498b-b2a7-2ad61e033e39" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/cef910d5-4950-461f-8cc8-73096df450e3" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/680ad4e4-ff84-4790-ba1d-99020856dc50" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/cff9bd68-0d39-4375-8890-03579ee02043" />

## No negative E-field

<img width="988" height="270" alt="image" src="https://github.com/user-attachments/assets/7028cbd6-4ece-4bb5-9ecb-c76d91abbb0e" />


| Thickness of second degrader (microns) | Energy range | Number of entries in file |
| --------------------------------------- | ------------ | ------------------------- |
| 120 | E < 1 keV | 1388 |
| 120 | E < 50 keV | 1424 |
| 120 | E > 50 keV | 7739 |

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/8c5816a9-e8d9-4b66-950b-c8e89bc5004c" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/21942b00-e002-4938-802c-ced585e6d6ef" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/c431d645-8a01-4c32-9abc-5425b0a32671" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/09ebafc6-3107-46a0-80b4-a629e51d1526" />

![energy_v_time_log](https://github.com/user-attachments/assets/6abf7150-365e-4381-a57a-62db5b925b70)

![energy_v_time_log_coded](https://github.com/user-attachments/assets/0ae20baa-2d2b-4915-b44f-75209c528a19)

## 130 microns instead of 120 microns 

| Thickness of second degrader (microns) | Energy range | Number of entries in file |
| --------------------------------------- | ------------ | ------------------------- |
| 130 | E < 1 keV | 1548 |
| 130 | E < 50 keV | 1604 |
| 130 | E > 50 keV | 7342 |

Due to no negative e-field wanted to see if adding some thickness to the second degrader would cause more to be captured and reach equilibrium 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/eaa27411-5e91-404e-9447-93c79b6dd13a" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/41ce6b7e-bb65-4038-818c-b8906adf625f" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/6e68d3b5-6768-47a5-a353-33eebb9bac19" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/cc99a917-2334-4388-b638-ca38ecb841b5" />

![energy_v_time_log](https://github.com/user-attachments/assets/8550d03b-9a70-4dd6-8ebf-940cd9ffbff9)


![energy_v_time_log_coded](https://github.com/user-attachments/assets/530f900a-3aea-486a-bed2-683bdfd4c158)

## 60 microns instead of 50 microns 

| Thickness of second degrader (microns) | Energy range | Number of entries in file |
| --------------------------------------- | ------------ | ------------------------- |
| 60 | E < 1 keV | 1783 |
| 60 | E < 50 keV | 1825 |
| 60 | E > 50 keV | 7336 |

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/de5a2095-e1f1-4dea-a619-94e504d732f8" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/2af3556c-8f06-45b0-bd99-0f6f9638f572" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/5ba4fe2f-00ea-4cee-9ff4-41ef83e425a5" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/872f2767-2ff7-4885-a350-cc14cf2b8c9a" />





