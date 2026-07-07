# Using Femm

Want to try and simulate a conical magnetic field, so will try to make a conical solenoid in Femm. Carried out the tutorial found at : https://www.femm.info/doku/doku.php?id=MagneticsTutorial 

Creating fieldmap generator lua script can be found [here](https://github.com/mhanes03/Simulating-low-energy/blob/main/FEMM/fieldmap_g4_format.lua)

## First attempt at making conical field in Femm

* Wanted to check that could first get the field to work and so didn't choose dimensions carefully 
* Plotted points at (10, 50) (40, 50) and (20, -50) (30, -50) with the problem set to axisymetric so it is (r,z)
* This was in the hope of having an initial radius of 15 mm and a final radius of 5 mm with a length of 100 mm, below shows the points together. Chose to do 1000 turns and 18AWG copper wire for the coils because this was what was used in the tutorial for a normal solenoid 

<img width="460" height="867" alt="image" src="https://github.com/user-attachments/assets/997c9707-04fa-4eca-92ef-8bbb2c9587a4" />

### Plotting the density plot 

<img width="442" height="867" alt="image" src="https://github.com/user-attachments/assets/6fd2ab42-d7bb-494a-a674-6102914d5ad9" />

<img width="287" height="452" alt="image" src="https://github.com/user-attachments/assets/a4b37f0a-a46c-4906-b206-5bdbfc606c2f" />

## Outputting the field map 

Found this forum answer about exporting the field maps : https://www.particleincell.com/2012/femm-export/ 

Think it makes sense to take the script shown in the link above and modify it so it directly makes the output file in the format for G4Beamline. To load this script into the programme you need to got to file on the answer and then open lua script. 

```lua
--bf_output.lua--
x1=10
x2=40
dx=0.001
 
y1=-50
y2=50
dy=0.001
 
ni = (x2-x1)/dx+2
nj = (y2-y1)/dy+2
 
handle=openfile("B.dat","w")
write(handle,"VARIABLES = x y B Bx Byn")
write(handle,format("ZONE I=%d J=%dn",ni,nj))
 
for j=0,nj-1,1 do
  for i=0,ni-1,1 do
  x=x1+i*dx
  y=y1+j*dy
  A,B1,B2=mo_getpointvalues(x,y)
  write(handle,x," ",y," ",sqrt(B1*B1+B2*B2)," ",B1," ",B2,"n")
 end
end
 
closefile(handle)
```

After modifying the script above got the script shown below, still want to add the dr and dz values using variables instead of hard coded the same with the current. The script below produced the output shown below. The extendZ flip=Br line mirrors the solenoid so that the whole field can be plotted in the fieldmap. nR is the number of lines in each block and nZ is the number of blocks. 

```lua
--bf_output.lua--
r1=0
r2=30
dr=10
 
z1=100
z2=200
dz=10
 
ni = (r2-r1)/dr+2
nj = (z2-z1)/dz+2
 
handle=openfile("B_g4format_2.dat","w")

write(handle,"# Fieldmap from Femm\n")
write(handle,"param current=5.0\n")
write(handle,"cylinder Z0=100 nR=5 dR=10 nZ=12 dZ=10\n")
write(handle,"extendZ flip=Br\n")
write(handle,"data\n")
 
for j=0,nj-1,1 do
  for i=0,ni-1,1 do
  r=r1+i*dr
  z=z1+j*dz
  A,B1,B2=mo_getpointvalues(r,z)
  write(handle,r,",",z,",",B1,",",B2,"\n")
 end
end
 
closefile(handle)

```

<img width="657" height="347" alt="image" src="https://github.com/user-attachments/assets/3529aa9d-7724-417f-8311-194b7bac06c6" />
<img width="312" height="435" alt="image" src="https://github.com/user-attachments/assets/4e6d6b4b-9d3a-49bf-af53-e1378e3bc6bf" />


## G4Beamline field map format 

<img width="450" height="505" alt="image" src="https://github.com/user-attachments/assets/2500a2f5-fba9-4443-b2d3-e66acacb4680" />

