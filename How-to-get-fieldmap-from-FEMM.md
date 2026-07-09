## FEMM

To get a fieldmap from FEMM you need to make a lua script, it is set up so far by loading a lua script into the GUI after making the field in the GUI. The script below should take the field from the program and put it into the fieldmap format for G4Beamline magnetic fieldmap. If you implement it you need to make sure that you have picked relevant radius and z values for your field, and the step in r and z, it is also set up for axisymmetric problem not a planar one. Also make sure the current value corresponds to your problem. 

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