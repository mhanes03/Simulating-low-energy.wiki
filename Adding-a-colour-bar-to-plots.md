# Plotting x versus y as a function of z 

When optimising the radius value of the cell x and y plots were created to see the beam profile as a function of z, this helped to see if the beam could fit in the cell, and if any were being scattered. To improve these plots added a colour bar which is able to correspond to the time the muon arrived at the specific z position. The first few plots contain the profiles from matching the stopping power to electric field. The plots after show the same x and y plots from the optimising the cell radius section but with this time colour coding. 

The gpl scripts that created these plots are shown below 

<details>
<summary>colour_code_x_y.gpl</summary>

```
# Load styles
load "~/nature.journal"
load "~/bluegold-sl.colour"

set format y '%1.0f'
set format x '%1.0f'

cd 'zntuples' 

start = 10
end = 510
step = 10

set cblabel 'Time (ns)'
################################ x versus y #############################################

set term pdfcairo
set autoscale 
set palette rgb 33,13,10
set colorbox

# Set axis labels
set xlabel "x (mm)"
set ylabel "y (mm)"

set output 'x_v_y_palette_one.pdf'

files(n) = sprintf('Z%d.txt', n)
do for [i=start:end:step] {p files(i) u 1:2:7 w p palette title sprintf('z = %d mm', i)}

################################ x versus y #############################################

set term pdfcairo
set autoscale 
set palette rgb 10,12,14
set colorbox

# Set axis labels
set xlabel "x (mm)"
set ylabel "y (mm)"

set output 'x_v_y_palette_two.pdf'

files(n) = sprintf('Z%d.txt', n)
do for [i=start:end:step] {p files(i) u 1:2:7 w p palette title sprintf('z = %d mm', i)}


################################ x versus y end #############################################

set term pdfcairo
set autoscale 
set palette rgb 33,13,10
set colorbox

# Set axis labels
set xlabel "x (mm)"
set ylabel "y (mm)"

set output 'x_v_y_palette_one_end.pdf'

p 'Z510.txt' u 1:2:7 w p palette title 'z = 1010 mm'

################################ x versus y end #############################################

set term pdfcairo
set autoscale 
set palette rgb 10,12,14
set colorbox

# Set axis labels
set xlabel "x (mm)"
set ylabel "y (mm)"

set output 'x_v_y_palette_two_end.pdf'

p 'Z510.txt' u 1:2:7 w p palette title 'z = 1010 mm'


########################################### Gifs ######################################
set term gif animate delay 50 loop 0 

set output 'x_y_two.gif'

# Set axis labels
set xlabel "x (mm)"
set ylabel "y (mm)"

# using autoscale
files(n) = sprintf('Z%d.txt', n)
do for [i=start:end:step] {p[-40:40][-40:40] files(i) u 1:2:7 w p palette title sprintf('z = %d mm', i)}

set term gif animate delay 50 loop 0 
set output 'x_y_one.gif'

# Set axis labels
set xlabel "x (mm)"
set ylabel "y (mm)"

set palette rgb 33,13,10
set colorbox

# using autoscale
files(n) = sprintf('Z%d.txt', n)
do for [i=start:end:step] {p[-40:40][-40:40] files(i) u 1:2:7 w p palette title sprintf('z = %d mm', i)}


exit 
```


</details>


<details>
<summary>colour_code_px_py.gpl</summary>

```
# Load styles
load "~/nature.journal"
load "~/bluegold-sl.colour"

set format y '%1.0f'
set format x '%1.0f'

cd 'zntuples' 

start = 10
end = 510
step = 10

set cblabel 'Time (ns)'
################################ x versus y #############################################

set term pdfcairo
set autoscale 
set palette rgb 33,13,10
set colorbox

# Set axis labels
set xlabel "Px (MeV/c)"
set ylabel "Py (MeV/c)"

set output 'px_v_py_palette_one.pdf'

files(n) = sprintf('Z%d.txt', n)
do for [i=start:end:step] {p files(i) u 4:5:7 w p palette title sprintf('z = %d mm', i)}

################################ x versus y #############################################

set term pdfcairo
set autoscale 
set palette rgb 10,12,14
set colorbox

# Set axis labels
set xlabel "Px (MeV/c)"
set ylabel "Py (MeV/c)"

set output 'px_v_py_palette_two.pdf'

files(n) = sprintf('Z%d.txt', n)
do for [i=start:end:step] {p files(i) u 4:5:7 w p palette title sprintf('z = %d mm', i)}


########################################### Gifs ######################################
set term gif animate delay 50 loop 0 

set output 'px_py_two.gif'

# Set axis labels
set xlabel "Px (MeV/c)"
set ylabel "Py (MeV/c)"

# using autoscale
files(n) = sprintf('Z%d.txt', n)
do for [i=start:end:step] {p[-10:10][-10:10] files(i) u 4:5:7 w p palette title sprintf('z = %d mm', i)}

set term gif animate delay 50 loop 0 
set output 'px_py_one.gif'

# Set axis labels
set xlabel "Px (MeV/c)"
set ylabel "Py (MeV/c)"

set palette rgb 33,13,10
set colorbox

# using autoscale
files(n) = sprintf('Z%d.txt', n)
do for [i=start:end:step] {p[-10:10][-10:10] files(i) u 4:5:7 w p palette title sprintf('z = %d mm', i)}


exit 
```


</details>



## x and y and Px and Py plots with time colour bar for $S = 50 \ MeV \ cm^2/g$
### $P = 50 \ mbar \ \ cell \ length = 500 \ mm \ \ cell \ radius = 30 \ mm $

![x_y_one](https://github.com/user-attachments/assets/93758c14-c881-4c03-b92b-6ba6403331c2)

### $P = 60 \ mbar \ \ cell \ length = 1000 \ mm \ \ cell \ radius = 40 \ mm $

![x_y_two](https://github.com/user-attachments/assets/fae09a78-7de2-4eb6-8305-0126c3e84421)


## x and y and Px and Py plots with time colour bar for $S = 1000 \ MeV \ cm^2/g$
### $P = 50 \ mbar \ \ cell \ length = 500 \ mm \ \ cell \ radius = 30 \ mm $

![x_y_one](https://github.com/user-attachments/assets/3462376c-6762-43df-8e45-3b254755c822)

### $P = 60 \ mbar \ \ cell \ length = 1000 \ mm \ \ cell \ radius = 40 \ mm $

![x_y_two](https://github.com/user-attachments/assets/8a24b493-3848-4184-a5bb-fd77abc53f77)

## Optimising cell radius 

### Radius = 5 mm

![x_y_two](https://github.com/user-attachments/assets/f4bc2c26-3f50-4357-8dc1-36254ecb414e)

![px_py_one](https://github.com/user-attachments/assets/e46f927b-7fe6-4961-84d2-b49bbd4f93c2)

### Radius = 10 mm 

![x_y_two](https://github.com/user-attachments/assets/5e3850fa-ec25-4625-a346-296ee1a2a586)

![px_py_one](https://github.com/user-attachments/assets/afa3a048-ffce-49e9-a8d2-c3ee6cd914c8)


### Radius = 20 mm 

![x_y_two](https://github.com/user-attachments/assets/0dc10ce1-ffd7-417a-81d7-5125be448ec2)

![px_py_one](https://github.com/user-attachments/assets/b8a745f7-8ce6-4635-aad7-8fe8097c82e5)

### Radius = 30 mm 

![x_y_two](https://github.com/user-attachments/assets/332c25f4-5c0e-4dea-8181-9a4d241bdc9d)

![px_py_one](https://github.com/user-attachments/assets/afcb67f7-117c-47bf-959a-0feff5f3efae)

### Radius = 40 mm 

![x_y_two](https://github.com/user-attachments/assets/cb574d1a-bb26-4305-b48c-c80ddfd47a36)

![px_py_one](https://github.com/user-attachments/assets/5c7f49a1-7f16-493f-9455-60806c0ac406)




