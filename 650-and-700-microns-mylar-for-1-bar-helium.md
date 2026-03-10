### Adding cell walls and cell end 

* For the cell walls and cell end defined peek using the materials command as shown below 

```
/musr/command material PEEK 1.32 3 C 19 H 12 O 3 
```

* Also changed the dimensions to be closer to real gas cells 
* Diameter = 24 mm, length = 29 mm, walls = 3 mm 
* Assumed the cell end was the same thickness as the cell walls 

### 650 microns mylar 100 microns Al 

### 60122 

* 300 mm gas cell 20 mm radius 
* 1 bar 290 K helium 
* 3 mm PEEK cell walls 
* 3 mm PEEK cell end 

<details>

<summary>60122.mac</summary>


```

#-----------------------------------------------------------------------
# Macro file for HiFi instrument simulation, reference version (JSL)
# version 60053 with full detector geom, Al degrader and SiC sample for laser expt 1710134 in May 2017, zero field, norm pol
# modified for Ti cell window and Al degrader June 2018 60080
# main bore at vacuum (G4_Galactic) or at atmosphere (G4_AIR). Change the following: SCMagnetBore BackwardDetExtnFill BackwardDetFlangeFill InstFlangeFill FlypastTankFill
# based on 60051, Al range curve measured with bore at atm and rad shield off. UB1/2=21.0,21.1A, M slits=150mm
# Unless specified otherwises, the default units are mm, ns, MeV, MeV/c.
# Lines starting with star "#" are comments.

# fit to raw data (Al / diamagnetic fraction) with EndErfc() in Mantid, x axis in mg/cm2:
# A=0.082680(0.000518) B=138.793229(0.106755) C=18.800031(0.248937) D=0.063647(0.000641)
# standard density of Al (GEANT4)=2.699 g/cm3
# so B=138.8/2.699*100 =514.2 um (mean penetration), C=69.66 um (half width of spread).
# results from this sim:
# M=28 +- 1 MeV/c: B=470.350(0.017) um ,C=99.074(0.035) um
# M=29 +- 1 MeV/c: B=541.733(0.020) um ,C=108.746(0.038) um
# M=28.614 +- 0.67 MeV/c:  B=513.025(0.001)um, C=71.048(0.003) um
# M=28.63 +- 0.66 MeV/c: B=514.662(0.001)um, C=70.599(0.003) um
# M=28.63 +- 0.65 MeV/c: B=514.642(0.001), C=69.851(0.003) um
# correct beam window r=40mm instead of 30!
# M=28.63 +- 0.65 MeV/c:  B=514.386(0.001), C=70.291(0.003) um

# calibration for Si
# Al thickness     Stopping mean, width
# 400um            -0.3293        0.08325
# 100um            0.01238        0.06049
# (changed rad shield window to 12um Al)
# 120um            -0.002717      0.05831
# 120um higher stats -0.002784      0.06072

###################################################################################
#############################  G E O M E T R Y  ###################################
###################################################################################
# Numbering: note UNIQUE
# -100: World (air = beamline area)
# -1 - -99: other Vacuum spaces
# 1-64: Detectors
# 100: Sample
# 110-119 Sample cell, etc
# 120-129 Cryostat inc Rad Shields
# 130,131 Magnet (solid) and its st. steel cruciform pipe
# 150-155 Forward detector bank
# 160-162 Beam pipe and window
# 170-175 Backward detector bank
# 190-193 & 199 Backward pipes and Flypast
# 201-264 Light guide curves
# 301-364 Light guide straights
# ROTATION MATRIXES:
/musr/command rotation matrix180y 0 1 0 180
/musr/command rotation matrix90y 0 1 0 90
/musr/command rotation matrix45y 0 1 0 45
/musr/command rotation matrix111 1 1 1 -120
# detector segments are at increments of 360/32=11.25 deg
# forward bank: "1" at the bottom and going round anticlockwise looking upstream
# to edit these tables easily copy into Excel and paste back
/musr/command	rotation	matrixE01	-180	-90	0
/musr/command	rotation	matrixE02	-168.75	-90	0
/musr/command	rotation	matrixE03	-157.5	-90	0
/musr/command	rotation	matrixE04	-146.25	-90	0
/musr/command	rotation	matrixE05	-135	-90	0
/musr/command	rotation	matrixE06	-123.75	-90	0
/musr/command	rotation	matrixE07	-112.5	-90	0
/musr/command	rotation	matrixE08	-101.25	-90	0
/musr/command	rotation	matrixE09	-90	-90	0
/musr/command	rotation	matrixE10	-78.75	-90	0
/musr/command	rotation	matrixE11	-67.5	-90	0
/musr/command	rotation	matrixE12	-56.25	-90	0
/musr/command	rotation	matrixE13	-45	-90	0
/musr/command	rotation	matrixE14	-33.75	-90	0
/musr/command	rotation	matrixE15	-22.5	-90	0
/musr/command	rotation	matrixE16	-11.25	-90	0
/musr/command	rotation	matrixE17	0	-90	0
/musr/command	rotation	matrixE18	11.25	-90	0
/musr/command	rotation	matrixE19	22.5	-90	0
/musr/command	rotation	matrixE20	33.75	-90	0
/musr/command	rotation	matrixE21	45	-90	0
/musr/command	rotation	matrixE22	56.25	-90	0
/musr/command	rotation	matrixE23	67.5	-90	0
/musr/command	rotation	matrixE24	78.75	-90	0
/musr/command	rotation	matrixE25	90	-90	0
/musr/command	rotation	matrixE26	101.25	-90	0
/musr/command	rotation	matrixE27	112.5	-90	0
/musr/command	rotation	matrixE28	123.75	-90	0
/musr/command	rotation	matrixE29	135	-90	0
/musr/command	rotation	matrixE30	146.25	-90	0
/musr/command	rotation	matrixE31	157.5	-90	0
/musr/command	rotation	matrixE32	168.75	-90	0
# array for outer surface of detector assy. Centre = central plane of scintillators themselves at +79mm world
# was 20 planes
#/musr/command	arrayDef	DetTankOuterZ	20	-25	-15	-15	-7	-7	-6	-5	9	13	13	30	36	36	466	466	481	481	663	663	666
#/musr/command	arrayDef	DetTankOuterRo	20	146	147.25	147.25	148.25	148.25	148.375	148.5	148.5	148.5	148.5	148.5	148.5	148.5	148.5	195	195	235	235	235	235
#/musr/command	arrayDef	DetTankOuterRi	20	116	116	105	105	33	32	32	32	36	87.5	87.5	93.5	127	127	127	127	127	127	145	145
# need to cut off at end of magnet (z=545 world or 466 local)
/musr/command	arrayDef	DetTankOuterZ	14	-25	-15	-15	-7	-7	-6	-5	9	13	13	30	36	36	466	
/musr/command	arrayDef	DetTankOuterRo	14	146	147.25	147.25	148.25	148.25	148.375	148.5	148.5	148.5	148.5	148.5	148.5	148.5	148.5	
/musr/command	arrayDef	DetTankOuterRi	14	116	116	105	105	33	32	32	32	36	87.5	87.5	93.5	127	127	
# array for "air filling" inside detector assy. Centre = central plane of scintillators at +79mm world
# was 12 planes
#/musr/command	arrayDef	DetTankInnerZ	12	-17	-3	-3	3	4	5	5	22	30	481	481	646
#/musr/command	arrayDef	DetTankInnerRo	12	141	144.5	144.5	146	146	146	146	146	146	146	235	235
#/musr/command	arrayDef	DetTankInnerRi	12	140	140	35	35	35	36	89	134	136	136	136	136
# cut off at 466mm
/musr/command	arrayDef	DetTankInnerZ	10	-17	-3	-3	3	4	5	5	22	30	466	
/musr/command	arrayDef	DetTankInnerRo	10	141	144.5	144.5	146	146	146	146	146	146	146	
/musr/command	arrayDef	DetTankInnerRi	10	140	140	35	35	35	36	89	134	136	136	
#
# --- WORLD VOLUME ---
/musr/command construct box  World  1000 1000 2000 G4_AIR 0 0 0 no_logical_volume norot dead -100
# --- Magnet --- with no side ports yet
# no detail of coils, etc. Magnet mean density about 1.0 g/cm2
/musr/command construct cruciform SCMagnetBody 750 100 225 545 757 G4_WATER 0 0 0 log_World norot dead 130
/musr/command construct cruciform SCMagnetTube 155 46.5 52 545 757 Steel 0 0 0 log_SCMagnetBody norot dead 131
# instrument pumped (G4_Galactic) or at atm (G4_AIR) below...
/musr/command construct cruciform SCMagnetBore 150 44.5 50 545 757 G4_Galactic 0 0 0 log_SCMagnetTube norot dead -1
# --- BEAMPIPE, flange and 50um window ---
# outer face of Det tank at 745world plus Inst flange 20 -> pipe inner end at 765
# pipe outer end at  765+12=777
/musr/command construct tubs BeamPipeExternal 76.1 82.5 116 0 360 G4_Al 0 0 -661 log_World norot dead 160
/musr/command construct tubs BeamPipeExternalFill 0 76.1 116 0 360 G4_Galactic 0 0 -661 log_World norot dead -2
/musr/command construct tubs StartingZone 0 200 611.5 0 360 G4_Galactic 0 0 -1388.5 log_World norot dead -3
# within bore. Front end of tube to 777-651=126 then flange of 12: window at 114: and 10
/musr/command arrayDef BeamPipeZ  9 -104 -126 -126 -136 -141 -141 -151 -151 -545
/musr/command arrayDef BeamPipeRi 9   40   40   51   51   56   56   66 76.1 76.1
/musr/command arrayDef BeamPipeRo 9   79   79   79   79   79 82.5 82.5 82.5 82.5
/musr/command construct polyconeA BeamPipeInternal 0 360 9 BeamPipeZ BeamPipeRi BeamPipeRo G4_Al 0 0 0 log_SCMagnetBore norot  dead 161
# beam pipe filling (vacuum) to allow most of magnet to be let up to atm
/musr/command arrayDef BeamPipeFillZ  9 -114.025 -126 -126 -136 -141 -141 -151 -151 -545
/musr/command arrayDef BeamPipeFillRi 9    0    0    0    0    0   0    0    0    0
/musr/command arrayDef BeamPipeFillRo 9   40   40   51   51   56   56   66 76.1 76.1
/musr/command construct polyconeA BeamPipeFill 0 360 9 BeamPipeFillZ BeamPipeFillRi BeamPipeFillRo G4_Galactic 0 0 0 log_SCMagnetBore norot  dead 161
# to anchor the field
/musr/command construct box  FieldOrigin  1 1 1 G4_Galactic 0 0 -300 log_BeamPipeFill norot dead -4
# beampipewindow now plain Mylar, 50 um. Assume flat!
/musr/command construct tubs BeamPipeWindow  0 40 0.025  0 360 G4_MYLAR     0 0 -114 log_SCMagnetBore norot dead 162
# --- SAMPLE and HOLDER ---
# basic version
#/musr/command construct box  SquareSamplePlate  5 5 2             G4_Al           0  0  1   log_SCMagnetBore    norot dead 110
#/musr/command construct tubs target  0 3 1 0 360             G4_Cu           0  0  -1   log_SquareSamplePlate    norot dead 100
# CCR with...
# base of Hot Stage piece at x=95.5, front of Cold flange 111.5
/musr/command construct tubs CCRHotDisc 0 23 3.5 0 360 G4_Cu -92 0 0  log_SCMagnetBore matrix90y dead 120
/musr/command construct box CCRHotFlange 21.5 23 3 G4_Cu -67 0 5 log_SCMagnetBore norot dead 121
/musr/command construct tubs CCRColdDisc 0 32 4 0 360 G4_Cu -115.5 0 0  log_SCMagnetBore matrix90y dead 122
/musr/command construct tubs CCRColdRod 0 8 100 0 360 G4_Cu -219.5 0 0  log_SCMagnetBore matrix90y dead 123
# shield (note 12um Al "kitchen" foil window)
/musr/command construct tubeWithWindows CCRRadShieldCan 39 40 95 35 120 35 120 G4_Al -25 0 0 log_SCMagnetBore matrix111 dead 124
/musr/command construct tubs CCRRadShieldWindows 40 40.012 50 0 360 G4_Al 0 0 0 log_SCMagnetBore matrix90y dead 125
#/musr/command construct tubs CCRRadShieldEnd 0 39 0.5 0 360 G4_Al 69.5 0 0 log_SCMagnetBore matrix90y dead 126
/musr/command construct tubs CCRRadShieldTube 34 40 100 0 360 G4_Al -220 0 0 log_SCMagnetBore matrix90y dead 127
# ordinary sample plate with 30mm hole, holes at x=53mm, with Si 400um wafer on front, plus Al foil (100um)
#/musr/command construct box  SquareSamplePlate  42.5 25 1             G4_Al           -17.5 0  1   log_SCMagnetBore    norot dead 110
#/musr/command construct tubs SamplePlateHole 0 15 1.0 0 360 G4_Galactic 17.5 0 0 log_SquareSamplePlate norot dead 102
#/musr/command construct box target  12.5 12.5 1.0             G4_SILICON_DIOXIDE           0  0 -1.0   log_SCMagnetBore    norot dead 100
#/musr/command construct box Degrader  25.0 25.0 0.4             G4_Al           0  0 -2.4   log_SCMagnetBore    norot dead 101

# ordinary sample plate with Ag plate on front (0.5mm)
#/musr/command construct box  SquareSamplePlate  42.5 25 1             G4_Al           -17.5 0  1   log_SCMagnetBore    norot dead 110
#/musr/command construct box  target  25 25 0.25             G4_Ag           0 0 -0.25   log_SCMagnetBore    norot dead 100
# Si wafer rotated 45deg? (matrix45y) and degraders in front
#/musr/command construct tubs target 0 25 0.5 0 360 G4_Si 0 0 0 log_SCMagnetBore norot dead 100
#/musr/command construct box FoilDegrader 30 30 0.01 G4_Ti 0 0 -20 log_SCMagnetBore norot dead 101

# flypast 10*10mm sample frame 3-SI-4106-023-00-A
# /musr/command construct box SamplePlateFlange 15 25 0.5 G4_Ag -45 0 1.5 log_SCMagnetBore norot dead 110
# /musr/command construct box SamplePlateTopEdge 14.5 1 0.5 G4_Ag -15.5 24 1.5 log_SCMagnetBore norot dead 111
# /musr/command construct box SamplePlateBottomEdge 14.5 1 0.5 G4_Ag -15.5 -24 1.5 log_SCMagnetBore norot dead 112
# /musr/command construct box SamplePlateTopBar 1 10 0.5 G4_Ag 0 15 1.5 log_SCMagnetBore norot dead 113
# /musr/command construct box SamplePlateBottomBar 1 10 0.5 G4_Ag 0 -15 1.5 log_SCMagnetBore norot dead 114
# /musr/command construct box SamplePlatePad 5 5 0.5 G4_Ag 0 0 1.5 log_SCMagnetBore norot dead 115
# /musr/command construct box target 5 5 0.5 G4_Cu 0 0 0.5 log_SCMagnetBore norot dead 100
# Liquid cell 2-SI-4106-011-00-G on 2mm Al adaptor plate (front z=0 back z=-2) cell contents -1.5 to -6.5 tube centre -3.5. Omit fill tube, stopper and screws.
# /musr/command construct box  AdaptorPlate  42.5 25 1             G4_Al           -17.5 0  1   log_SCMagnetBore    norot dead 110
# /musr/command construct box  LiqCellBack   25 25 0.75             G4_Ti           0  0  -0.75   log_SCMagnetBore    norot dead 111
# /musr/command construct tubs target  0 19 2.5 0 360             G4_BENZENE           0  0  -4   log_SCMagnetBore    norot dead 100
# /musr/command construct tubs LiqCellBarrel 19 24 2   0 360       G4_Ti            0 0 -3.5 log_SCMagnetBore    norot dead 112
# /musr/command construct tubs LiqCellFlange 19 25 0.5 0 360          G4_Ti            0 0 -6.0 log_SCMagnetBore    norot dead 113
# /musr/command construct tubs LiqCellWindow 0 25 0.05  0 360          G4_Ti            0 0 -6.55 log_SCMagnetBore    norot dead 114
# /musr/command construct tubs LiqCellBezel 19 25 0.5   0 360       G4_Ti            0 0 -7.10 log_SCMagnetBore    norot dead 115

# laser/solid cell, approximate
# SiC sample 0.33mm, Al window/degrader 0.35mm
#/musr/command material SiC 3.21 2 Si 1 C 1
#/musr/command construct tubs CellDegrader 0 25 0.095 0 360  G4_Al  0 0 -3.0 log_SCMagnetBore norot dead 114
#/musr/command construct tubs CellMuonWindow 0 25 0.050 0 360  G4_Ti  0 0 -2.0 log_SCMagnetBore norot dead 114
#/musr/command construct tubs target 0 25 0.165 0 360  SiC  0 0 0 log_SCMagnetBore norot dead 100
#/musr/command construct tubs LaserWindow 0 25 3.0 0 360  G4_SILICON_DIOXIDE  0 0 4.0 log_SCMagnetBore norot dead 100

/musr/command construct tubs CellDegrader 0 20 0.325 0 360  G4_MYLAR  0 0 -111 log_SCMagnetBore norot dead 114
/musr/command construct tubs Electrode 0 20 0.05 0 360  G4_Al  0 0 -110 log_SCMagnetBore norot dead 113

/musr/command material He 1.6e-4 1 He 1
/musr/command material PEEK 1.32 3 C 19 H 12 O 3 

/musr/command construct tubs gas_cell 0 20 150 0 360 He 0 0 50 log_SCMagnetBore norot dead 100 
/musr/command construct tubs gas_cell_walls 20 23 145 0 360 PEEK 0 0 50 log_SCMagnetBore norot dead 111
/musr/command construct tubs gas_cell_end 0 23 1.5 0 360 PEEK 0 0 210 log_SCMagnetBore norot dead 112 

# ---f
# detector banks:
# degrader 5mm thick. Inner radius 32mm outer 109mm. Face nearest detectors at +-72mm. This model excludes outer flange
/musr/command construct tubs  ForwardDetDegrader 32 109 2.5 0 360 Brass 0 0 -69.49 log_SCMagnetBore norot dead 156
/musr/command construct tubs BackwardDetDegrader 32 109 2.5 0 360 Brass 0 0  69.49 log_SCMagnetBore norot dead 176

# solid Al block (polycone), containing air space (another polycone), in turn containing scintillators (trapezoids, etc)
# forward detector bank
/musr/command construct polyconeA ForwardDetAssy 0 360 14 DetTankOuterZ DetTankOuterRi DetTankOuterRo G4_Al 0 0 -79 log_SCMagnetBore matrix180y dead 150
/musr/command construct polyconeA ForwardDetBank 0 360 10 DetTankInnerZ DetTankInnerRi DetTankInnerRo G4_AIR 0 0 0 log_ForwardDetAssy norot dead 151
# --- SCINTILLATOR --- check dimensions, has overlap!
/musr/command	construct	trd	ScintF1	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	0	-72	0	log_ForwardDetBank	matrixE01	musr/ScintSD	1
/musr/command	construct	trd	ScintF32	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	14.04650319	-70.61654019	0	log_ForwardDetBank	matrixE02	musr/ScintSD	32
/musr/command	construct	trd	ScintF31	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	27.55320713	-66.51932634	0	log_ForwardDetBank	matrixE03	musr/ScintSD	31
/musr/command	construct	trd	ScintF30	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	40.00105678	-59.86581209	0	log_ForwardDetBank	matrixE04	musr/ScintSD	30
/musr/command	construct	trd	ScintF29	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	50.91168825	-50.91168825	0	log_ForwardDetBank	matrixE05	musr/ScintSD	29
/musr/command	construct	trd	ScintF28	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	59.86581209	-40.00105678	0	log_ForwardDetBank	matrixE06	musr/ScintSD	28
/musr/command	construct	trd	ScintF27	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	66.51932634	-27.55320713	0	log_ForwardDetBank	matrixE07	musr/ScintSD	27
/musr/command	construct	trd	ScintF26	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	70.61654019	-14.04650319	0	log_ForwardDetBank	matrixE08	musr/ScintSD	26
/musr/command	construct	trd	ScintF25	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	72	-4.41E-15	0	log_ForwardDetBank	matrixE09	musr/ScintSD	25
/musr/command	construct	trd	ScintF24	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	70.61654019	14.04650319	0	log_ForwardDetBank	matrixE10	musr/ScintSD	24
/musr/command	construct	trd	ScintF23	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	66.51932634	27.55320713	0	log_ForwardDetBank	matrixE11	musr/ScintSD	23
/musr/command	construct	trd	ScintF22	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	59.86581209	40.00105678	0	log_ForwardDetBank	matrixE12	musr/ScintSD	22
/musr/command	construct	trd	ScintF21	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	50.91168825	50.91168825	0	log_ForwardDetBank	matrixE13	musr/ScintSD	21
/musr/command	construct	trd	ScintF20	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	40.00105678	59.86581209	0	log_ForwardDetBank	matrixE14	musr/ScintSD	20
/musr/command	construct	trd	ScintF19	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	27.55320713	66.51932634	0	log_ForwardDetBank	matrixE15	musr/ScintSD	19
/musr/command	construct	trd	ScintF18	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	14.04650319	70.61654019	0	log_ForwardDetBank	matrixE16	musr/ScintSD	18
/musr/command	construct	trd	ScintF17	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	8.82E-15	72	0	log_ForwardDetBank	matrixE17	musr/ScintSD	17
/musr/command	construct	trd	ScintF16	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-14.04650319	70.61654019	0	log_ForwardDetBank	matrixE18	musr/ScintSD	16
/musr/command	construct	trd	ScintF15	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-27.55320713	66.51932634	0	log_ForwardDetBank	matrixE19	musr/ScintSD	15
/musr/command	construct	trd	ScintF14	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-40.00105678	59.86581209	0	log_ForwardDetBank	matrixE20	musr/ScintSD	14
/musr/command	construct	trd	ScintF13	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-50.91168825	50.91168825	0	log_ForwardDetBank	matrixE21	musr/ScintSD	13
/musr/command	construct	trd	ScintF12	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-59.86581209	40.00105678	0	log_ForwardDetBank	matrixE22	musr/ScintSD	12
/musr/command	construct	trd	ScintF11	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-66.51932634	27.55320713	0	log_ForwardDetBank	matrixE23	musr/ScintSD	11
/musr/command	construct	trd	ScintF10	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-70.61654019	14.04650319	0	log_ForwardDetBank	matrixE24	musr/ScintSD	10
/musr/command	construct	trd	ScintF9	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-72	1.32E-14	0	log_ForwardDetBank	matrixE25	musr/ScintSD	9
/musr/command	construct	trd	ScintF8	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-70.61654019	-14.04650319	0	log_ForwardDetBank	matrixE26	musr/ScintSD	8
/musr/command	construct	trd	ScintF7	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-66.51932634	-27.55320713	0	log_ForwardDetBank	matrixE27	musr/ScintSD	7
/musr/command	construct	trd	ScintF6	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-59.86581209	-40.00105678	0	log_ForwardDetBank	matrixE28	musr/ScintSD	6
/musr/command	construct	trd	ScintF5	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-50.91168825	-50.91168825	0	log_ForwardDetBank	matrixE29	musr/ScintSD	5
/musr/command	construct	trd	ScintF4	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-40.00105678	-59.86581209	0	log_ForwardDetBank	matrixE30	musr/ScintSD	4
/musr/command	construct	trd	ScintF3	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-27.55320713	-66.51932634	0	log_ForwardDetBank	matrixE31	musr/ScintSD	3
/musr/command	construct	trd	ScintF2	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-14.04650319	-70.61654019	0	log_ForwardDetBank	matrixE32	musr/ScintSD	2
# curved light guide ends cross section 20.8*5, r=27 inner
/musr/command	construct	tubs	CurveF17	27	32	10.4	90	90	G4_PLEXIGLASS	0	109	29.5	log_ForwardDetBank	matrixE09	dead	217
/musr/command	construct	tubs	CurveF18	27	32	10.4	90	90	G4_PLEXIGLASS	21.2648451	106.9055956	29.5	log_ForwardDetBank	matrixE08	dead	218
/musr/command	construct	tubs	CurveF19	27	32	10.4	90	90	G4_PLEXIGLASS	41.71249413	100.702869	29.5	log_ForwardDetBank	matrixE07	dead	219
/musr/command	construct	tubs	CurveF20	27	32	10.4	90	90	G4_PLEXIGLASS	60.5571554	90.63018774	29.5	log_ForwardDetBank	matrixE06	dead	220
/musr/command	construct	tubs	CurveF21	27	32	10.4	90	90	G4_PLEXIGLASS	77.07463915	77.07463915	29.5	log_ForwardDetBank	matrixE05	dead	221
/musr/command	construct	tubs	CurveF22	27	32	10.4	90	90	G4_PLEXIGLASS	90.63018774	60.5571554	29.5	log_ForwardDetBank	matrixE04	dead	222
/musr/command	construct	tubs	CurveF23	27	32	10.4	90	90	G4_PLEXIGLASS	100.702869	41.71249413	29.5	log_ForwardDetBank	matrixE03	dead	223
/musr/command	construct	tubs	CurveF24	27	32	10.4	90	90	G4_PLEXIGLASS	106.9055956	21.2648451	29.5	log_ForwardDetBank	matrixE02	dead	224
/musr/command	construct	tubs	CurveF25	27	32	10.4	90	90	G4_PLEXIGLASS	109	6.68E-15	29.5	log_ForwardDetBank	matrixE01	dead	225
/musr/command	construct	tubs	CurveF26	27	32	10.4	90	90	G4_PLEXIGLASS	106.9055956	-21.2648451	29.5	log_ForwardDetBank	matrixE32	dead	226
/musr/command	construct	tubs	CurveF27	27	32	10.4	90	90	G4_PLEXIGLASS	100.702869	-41.71249413	29.5	log_ForwardDetBank	matrixE31	dead	227
/musr/command	construct	tubs	CurveF28	27	32	10.4	90	90	G4_PLEXIGLASS	90.63018774	-60.5571554	29.5	log_ForwardDetBank	matrixE30	dead	228
/musr/command	construct	tubs	CurveF29	27	32	10.4	90	90	G4_PLEXIGLASS	77.07463915	-77.07463915	29.5	log_ForwardDetBank	matrixE29	dead	229
/musr/command	construct	tubs	CurveF30	27	32	10.4	90	90	G4_PLEXIGLASS	60.5571554	-90.63018774	29.5	log_ForwardDetBank	matrixE28	dead	230
/musr/command	construct	tubs	CurveF31	27	32	10.4	90	90	G4_PLEXIGLASS	41.71249413	-100.702869	29.5	log_ForwardDetBank	matrixE27	dead	231
/musr/command	construct	tubs	CurveF32	27	32	10.4	90	90	G4_PLEXIGLASS	21.2648451	-106.9055956	29.5	log_ForwardDetBank	matrixE26	dead	232
/musr/command	construct	tubs	CurveF01	27	32	10.4	90	90	G4_PLEXIGLASS	1.34E-14	-109	29.5	log_ForwardDetBank	matrixE25	dead	201
/musr/command	construct	tubs	CurveF02	27	32	10.4	90	90	G4_PLEXIGLASS	-21.2648451	-106.9055956	29.5	log_ForwardDetBank	matrixE24	dead	202
/musr/command	construct	tubs	CurveF03	27	32	10.4	90	90	G4_PLEXIGLASS	-41.71249413	-100.702869	29.5	log_ForwardDetBank	matrixE23	dead	203
/musr/command	construct	tubs	CurveF04	27	32	10.4	90	90	G4_PLEXIGLASS	-60.5571554	-90.63018774	29.5	log_ForwardDetBank	matrixE22	dead	204
/musr/command	construct	tubs	CurveF05	27	32	10.4	90	90	G4_PLEXIGLASS	-77.07463915	-77.07463915	29.5	log_ForwardDetBank	matrixE21	dead	205
/musr/command	construct	tubs	CurveF06	27	32	10.4	90	90	G4_PLEXIGLASS	-90.63018774	-60.5571554	29.5	log_ForwardDetBank	matrixE20	dead	206
/musr/command	construct	tubs	CurveF07	27	32	10.4	90	90	G4_PLEXIGLASS	-100.702869	-41.71249413	29.5	log_ForwardDetBank	matrixE19	dead	207
/musr/command	construct	tubs	CurveF08	27	32	10.4	90	90	G4_PLEXIGLASS	-106.9055956	-21.2648451	29.5	log_ForwardDetBank	matrixE18	dead	208
/musr/command	construct	tubs	CurveF09	27	32	10.4	90	90	G4_PLEXIGLASS	-109	-2.00E-14	29.5	log_ForwardDetBank	matrixE17	dead	209
/musr/command	construct	tubs	CurveF10	27	32	10.4	90	90	G4_PLEXIGLASS	-106.9055956	21.2648451	29.5	log_ForwardDetBank	matrixE16	dead	210
/musr/command	construct	tubs	CurveF11	27	32	10.4	90	90	G4_PLEXIGLASS	-100.702869	41.71249413	29.5	log_ForwardDetBank	matrixE15	dead	211
/musr/command	construct	tubs	CurveF12	27	32	10.4	90	90	G4_PLEXIGLASS	-90.63018774	60.5571554	29.5	log_ForwardDetBank	matrixE14	dead	212
/musr/command	construct	tubs	CurveF13	27	32	10.4	90	90	G4_PLEXIGLASS	-77.07463915	77.07463915	29.5	log_ForwardDetBank	matrixE13	dead	213
/musr/command	construct	tubs	CurveF14	27	32	10.4	90	90	G4_PLEXIGLASS	-60.5571554	90.63018774	29.5	log_ForwardDetBank	matrixE12	dead	214
/musr/command	construct	tubs	CurveF15	27	32	10.4	90	90	G4_PLEXIGLASS	-41.71249413	100.702869	29.5	log_ForwardDetBank	matrixE11	dead	215
/musr/command	construct	tubs	CurveF16	27	32	10.4	90	90	G4_PLEXIGLASS	-21.2648451	106.9055956	29.5	log_ForwardDetBank	matrixE10	dead	216

# light guides overall length 557 from curve centres. Now sliced off at end of magnet (z=545w, 466d) instead of ending at 586.5d. Start 29.5 end 465.5 L/2=218 c=247.5
/musr/command	construct	box	GuideF17	10.4	218	2.5	G4_PLEXIGLASS	0	138.5	247.5	log_ForwardDetBank	matrixE01	dead	317
/musr/command	construct	box	GuideF18	10.4	218	2.5	G4_PLEXIGLASS	27.0200096	135.8387613	247.5	log_ForwardDetBank	matrixE32	dead	318
/musr/command	construct	box	GuideF20	10.4	218	2.5	G4_PLEXIGLASS	76.94647727	115.1585413	247.5	log_ForwardDetBank	matrixE30	dead	320
/musr/command	construct	box	GuideF21	10.4	218	2.5	G4_PLEXIGLASS	97.93428919	97.93428919	247.5	log_ForwardDetBank	matrixE29	dead	321
/musr/command	construct	box	GuideF22	10.4	218	2.5	G4_PLEXIGLASS	115.1585413	76.94647727	247.5	log_ForwardDetBank	matrixE28	dead	322
/musr/command	construct	box	GuideF23	10.4	218	2.5	G4_PLEXIGLASS	127.9573153	53.00165538	247.5	log_ForwardDetBank	matrixE27	dead	323
/musr/command	construct	box	GuideF24	10.4	218	2.5	G4_PLEXIGLASS	135.8387613	27.0200096	247.5	log_ForwardDetBank	matrixE26	dead	324
/musr/command	construct	box	GuideF25	10.4	218	2.5	G4_PLEXIGLASS	138.5	8.48E-15	247.5	log_ForwardDetBank	matrixE25	dead	325
/musr/command	construct	box	GuideF26	10.4	218	2.5	G4_PLEXIGLASS	135.8387613	-27.0200096	247.5	log_ForwardDetBank	matrixE24	dead	326
/musr/command	construct	box	GuideF27	10.4	218	2.5	G4_PLEXIGLASS	127.9573153	-53.00165538	247.5	log_ForwardDetBank	matrixE23	dead	327
/musr/command	construct	box	GuideF28	10.4	218	2.5	G4_PLEXIGLASS	115.1585413	-76.94647727	247.5	log_ForwardDetBank	matrixE22	dead	328
/musr/command	construct	box	GuideF29	10.4	218	2.5	G4_PLEXIGLASS	97.93428919	-97.93428919	247.5	log_ForwardDetBank	matrixE21	dead	329
/musr/command	construct	box	GuideF30	10.4	218	2.5	G4_PLEXIGLASS	76.94647727	-115.1585413	247.5	log_ForwardDetBank	matrixE20	dead	330
/musr/command	construct	box	GuideF31	10.4	218	2.5	G4_PLEXIGLASS	53.00165538	-127.9573153	247.5	log_ForwardDetBank	matrixE19	dead	331
/musr/command	construct	box	GuideF32	10.4	218	2.5	G4_PLEXIGLASS	27.0200096	-135.8387613	247.5	log_ForwardDetBank	matrixE18	dead	332
/musr/command	construct	box	GuideF01	10.4	218	2.5	G4_PLEXIGLASS	1.70E-14	-138.5	247.5	log_ForwardDetBank	matrixE17	dead	301
/musr/command	construct	box	GuideF02	10.4	218	2.5	G4_PLEXIGLASS	-27.0200096	-135.8387613	247.5	log_ForwardDetBank	matrixE16	dead	302
/musr/command	construct	box	GuideF03	10.4	218	2.5	G4_PLEXIGLASS	-53.00165538	-127.9573153	247.5	log_ForwardDetBank	matrixE15	dead	303
/musr/command	construct	box	GuideF04	10.4	218	2.5	G4_PLEXIGLASS	-76.94647727	-115.1585413	247.5	log_ForwardDetBank	matrixE14	dead	304
/musr/command	construct	box	GuideF05	10.4	218	2.5	G4_PLEXIGLASS	-97.93428919	-97.93428919	247.5	log_ForwardDetBank	matrixE13	dead	305
/musr/command	construct	box	GuideF06	10.4	218	2.5	G4_PLEXIGLASS	-115.1585413	-76.94647727	247.5	log_ForwardDetBank	matrixE12	dead	306
/musr/command	construct	box	GuideF07	10.4	218	2.5	G4_PLEXIGLASS	-127.9573153	-53.00165538	247.5	log_ForwardDetBank	matrixE11	dead	307
/musr/command	construct	box	GuideF08	10.4	218	2.5	G4_PLEXIGLASS	-135.8387613	-27.0200096	247.5	log_ForwardDetBank	matrixE10	dead	308
/musr/command	construct	box	GuideF09	10.4	218	2.5	G4_PLEXIGLASS	-138.5	-2.55E-14	247.5	log_ForwardDetBank	matrixE09	dead	309
/musr/command	construct	box	GuideF10	10.4	218	2.5	G4_PLEXIGLASS	-135.8387613	27.0200096	247.5	log_ForwardDetBank	matrixE08	dead	310
/musr/command	construct	box	GuideF11	10.4	218	2.5	G4_PLEXIGLASS	-127.9573153	53.00165538	247.5	log_ForwardDetBank	matrixE07	dead	311
/musr/command	construct	box	GuideF12	10.4	218	2.5	G4_PLEXIGLASS	-115.1585413	76.94647727	247.5	log_ForwardDetBank	matrixE06	dead	312
/musr/command	construct	box	GuideF13	10.4	218	2.5	G4_PLEXIGLASS	-97.93428919	97.93428919	247.5	log_ForwardDetBank	matrixE05	dead	313
/musr/command	construct	box	GuideF14	10.4	218	2.5	G4_PLEXIGLASS	-76.94647727	115.1585413	247.5	log_ForwardDetBank	matrixE04	dead	314
/musr/command	construct	box	GuideF15	10.4	218	2.5	G4_PLEXIGLASS	-53.00165538	127.9573153	247.5	log_ForwardDetBank	matrixE03	dead	315
/musr/command	construct	box	GuideF16	10.4	218	2.5	G4_PLEXIGLASS	-27.0200096	135.8387613	247.5	log_ForwardDetBank	matrixE02	dead	316

/musr/command construct polyconeA BackwardDetAssy 0 360 14 DetTankOuterZ DetTankOuterRi DetTankOuterRo G4_Al 0 0 79 log_SCMagnetBore norot dead 170
/musr/command construct polyconeA BackwardDetBank 0 360 10 DetTankInnerZ DetTankInnerRi DetTankInnerRo G4_AIR 0 0 0 log_BackwardDetAssy norot dead 171
# separate piece for the lining of the backward housing to distinguish from around scintillators (flypast muons may stop here). Sawn off at magnet end, continues in separate piece.
/musr/command construct tubs BackwardHousingBore 127 136 215 0 360 G4_Al 0 0 251 log_BackwardDetAssy norot dead 174
# --- SCINTILLATOR ---
/musr/command	construct	trd	ScintB64	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	0	-72	0	log_BackwardDetBank	matrixE01	musr/ScintSD	64
/musr/command	construct	trd	ScintB63	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	14.04650319	-70.61654019	0	log_BackwardDetBank	matrixE02	musr/ScintSD	63
/musr/command	construct	trd	ScintB62	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	27.55320713	-66.51932634	0	log_BackwardDetBank	matrixE03	musr/ScintSD	62
/musr/command	construct	trd	ScintB61	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	40.00105678	-59.86581209	0	log_BackwardDetBank	matrixE04	musr/ScintSD	61
/musr/command	construct	trd	ScintB60	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	50.91168825	-50.91168825	0	log_BackwardDetBank	matrixE05	musr/ScintSD	60
/musr/command	construct	trd	ScintB59	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	59.86581209	-40.00105678	0	log_BackwardDetBank	matrixE06	musr/ScintSD	59
/musr/command	construct	trd	ScintB58	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	66.51932634	-27.55320713	0	log_BackwardDetBank	matrixE07	musr/ScintSD	58
/musr/command	construct	trd	ScintB57	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	70.61654019	-14.04650319	0	log_BackwardDetBank	matrixE08	musr/ScintSD	57
/musr/command	construct	trd	ScintB56	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	72	-4.41053E-15	0	log_BackwardDetBank	matrixE09	musr/ScintSD	56
/musr/command	construct	trd	ScintB55	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	70.61654019	14.04650319	0	log_BackwardDetBank	matrixE10	musr/ScintSD	55
/musr/command	construct	trd	ScintB54	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	66.51932634	27.55320713	0	log_BackwardDetBank	matrixE11	musr/ScintSD	54
/musr/command	construct	trd	ScintB53	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	59.86581209	40.00105678	0	log_BackwardDetBank	matrixE12	musr/ScintSD	53
/musr/command	construct	trd	ScintB52	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	50.91168825	50.91168825	0	log_BackwardDetBank	matrixE13	musr/ScintSD	52
/musr/command	construct	trd	ScintB51	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	40.00105678	59.86581209	0	log_BackwardDetBank	matrixE14	musr/ScintSD	51
/musr/command	construct	trd	ScintB50	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	27.55320713	66.51932634	0	log_BackwardDetBank	matrixE15	musr/ScintSD	50
/musr/command	construct	trd	ScintB49	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	14.04650319	70.61654019	0	log_BackwardDetBank	matrixE16	musr/ScintSD	49
/musr/command	construct	trd	ScintB48	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	8.82107E-15	72	0	log_BackwardDetBank	matrixE17	musr/ScintSD	48
/musr/command	construct	trd	ScintB47	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-14.04650319	70.61654019	0	log_BackwardDetBank	matrixE18	musr/ScintSD	47
/musr/command	construct	trd	ScintB46	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-27.55320713	66.51932634	0	log_BackwardDetBank	matrixE19	musr/ScintSD	46
/musr/command	construct	trd	ScintB45	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-40.00105678	59.86581209	0	log_BackwardDetBank	matrixE20	musr/ScintSD	45
/musr/command	construct	trd	ScintB44	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-50.91168825	50.91168825	0	log_BackwardDetBank	matrixE21	musr/ScintSD	44
/musr/command	construct	trd	ScintB43	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-59.86581209	40.00105678	0	log_BackwardDetBank	matrixE22	musr/ScintSD	43
/musr/command	construct	trd	ScintB42	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-66.51932634	27.55320713	0	log_BackwardDetBank	matrixE23	musr/ScintSD	42
/musr/command	construct	trd	ScintB41	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-70.61654019	14.04650319	0	log_BackwardDetBank	matrixE24	musr/ScintSD	41
/musr/command	construct	trd	ScintB40	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-72	1.32316E-14	0	log_BackwardDetBank	matrixE25	musr/ScintSD	40
/musr/command	construct	trd	ScintB39	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-70.61654019	-14.04650319	0	log_BackwardDetBank	matrixE26	musr/ScintSD	39
/musr/command	construct	trd	ScintB38	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-66.51932634	-27.55320713	0	log_BackwardDetBank	matrixE27	musr/ScintSD	38
/musr/command	construct	trd	ScintB37	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-59.86581209	-40.00105678	0	log_BackwardDetBank	matrixE28	musr/ScintSD	37
/musr/command	construct	trd	ScintB36	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-50.91168825	-50.91168825	0	log_BackwardDetBank	matrixE29	musr/ScintSD	36
/musr/command	construct	trd	ScintB35	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-40.00105678	-59.86581209	0	log_BackwardDetBank	matrixE30	musr/ScintSD	35
/musr/command	construct	trd	ScintB34	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-27.55320713	-66.51932634	0	log_BackwardDetBank	matrixE31	musr/ScintSD	34
/musr/command	construct	trd	ScintB33	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-14.04650319	-70.61654019	0	log_BackwardDetBank	matrixE32	musr/ScintSD	33
#
/musr/command	construct	tubs	CurveB48	27	32	10.4	90	90	G4_PLEXIGLASS	0	109	29.5	log_BackwardDetBank	matrixE09	dead	248
/musr/command	construct	tubs	CurveB49	27	32	10.4	90	90	G4_PLEXIGLASS	21.2648451	106.9055956	29.5	log_BackwardDetBank	matrixE08	dead	249
/musr/command	construct	tubs	CurveB50	27	32	10.4	90	90	G4_PLEXIGLASS	41.71249413	100.702869	29.5	log_BackwardDetBank	matrixE07	dead	250
/musr/command	construct	tubs	CurveB51	27	32	10.4	90	90	G4_PLEXIGLASS	60.5571554	90.63018774	29.5	log_BackwardDetBank	matrixE06	dead	251
/musr/command	construct	tubs	CurveB52	27	32	10.4	90	90	G4_PLEXIGLASS	77.07463915	77.07463915	29.5	log_BackwardDetBank	matrixE05	dead	252
/musr/command	construct	tubs	CurveB53	27	32	10.4	90	90	G4_PLEXIGLASS	90.63018774	60.5571554	29.5	log_BackwardDetBank	matrixE04	dead	253
/musr/command	construct	tubs	CurveB54	27	32	10.4	90	90	G4_PLEXIGLASS	100.702869	41.71249413	29.5	log_BackwardDetBank	matrixE03	dead	254
/musr/command	construct	tubs	CurveB55	27	32	10.4	90	90	G4_PLEXIGLASS	106.9055956	21.2648451	29.5	log_BackwardDetBank	matrixE02	dead	255
/musr/command	construct	tubs	CurveB56	27	32	10.4	90	90	G4_PLEXIGLASS	109	6.68E-15	29.5	log_BackwardDetBank	matrixE01	dead	256
/musr/command	construct	tubs	CurveB57	27	32	10.4	90	90	G4_PLEXIGLASS	106.9055956	-21.2648451	29.5	log_BackwardDetBank	matrixE32	dead	257
/musr/command	construct	tubs	CurveB58	27	32	10.4	90	90	G4_PLEXIGLASS	100.702869	-41.71249413	29.5	log_BackwardDetBank	matrixE31	dead	258
/musr/command	construct	tubs	CurveB59	27	32	10.4	90	90	G4_PLEXIGLASS	90.63018774	-60.5571554	29.5	log_BackwardDetBank	matrixE30	dead	259
/musr/command	construct	tubs	CurveB60	27	32	10.4	90	90	G4_PLEXIGLASS	77.07463915	-77.07463915	29.5	log_BackwardDetBank	matrixE29	dead	260
/musr/command	construct	tubs	CurveB61	27	32	10.4	90	90	G4_PLEXIGLASS	60.5571554	-90.63018774	29.5	log_BackwardDetBank	matrixE28	dead	261
/musr/command	construct	tubs	CurveB62	27	32	10.4	90	90	G4_PLEXIGLASS	41.71249413	-100.702869	29.5	log_BackwardDetBank	matrixE27	dead	262
/musr/command	construct	tubs	CurveB63	27	32	10.4	90	90	G4_PLEXIGLASS	21.2648451	-106.9055956	29.5	log_BackwardDetBank	matrixE26	dead	263
/musr/command	construct	tubs	CurveB64	27	32	10.4	90	90	G4_PLEXIGLASS	1.34E-14	-109	29.5	log_BackwardDetBank	matrixE25	dead	264
/musr/command	construct	tubs	CurveB33	27	32	10.4	90	90	G4_PLEXIGLASS	-21.2648451	-106.9055956	29.5	log_BackwardDetBank	matrixE24	dead	233
/musr/command	construct	tubs	CurveB34	27	32	10.4	90	90	G4_PLEXIGLASS	-41.71249413	-100.702869	29.5	log_BackwardDetBank	matrixE23	dead	234
/musr/command	construct	tubs	CurveB35	27	32	10.4	90	90	G4_PLEXIGLASS	-60.5571554	-90.63018774	29.5	log_BackwardDetBank	matrixE22	dead	235
/musr/command	construct	tubs	CurveB36	27	32	10.4	90	90	G4_PLEXIGLASS	-77.07463915	-77.07463915	29.5	log_BackwardDetBank	matrixE21	dead	236
/musr/command	construct	tubs	CurveB37	27	32	10.4	90	90	G4_PLEXIGLASS	-90.63018774	-60.5571554	29.5	log_BackwardDetBank	matrixE20	dead	237
/musr/command	construct	tubs	CurveB38	27	32	10.4	90	90	G4_PLEXIGLASS	-100.702869	-41.71249413	29.5	log_BackwardDetBank	matrixE19	dead	238
/musr/command	construct	tubs	CurveB39	27	32	10.4	90	90	G4_PLEXIGLASS	-106.9055956	-21.2648451	29.5	log_BackwardDetBank	matrixE18	dead	239
/musr/command	construct	tubs	CurveB40	27	32	10.4	90	90	G4_PLEXIGLASS	-109	-2.00E-14	29.5	log_BackwardDetBank	matrixE17	dead	240
/musr/command	construct	tubs	CurveB41	27	32	10.4	90	90	G4_PLEXIGLASS	-106.9055956	21.2648451	29.5	log_BackwardDetBank	matrixE16	dead	241
/musr/command	construct	tubs	CurveB42	27	32	10.4	90	90	G4_PLEXIGLASS	-100.702869	41.71249413	29.5	log_BackwardDetBank	matrixE15	dead	242
/musr/command	construct	tubs	CurveB43	27	32	10.4	90	90	G4_PLEXIGLASS	-90.63018774	60.5571554	29.5	log_BackwardDetBank	matrixE14	dead	243
/musr/command	construct	tubs	CurveB44	27	32	10.4	90	90	G4_PLEXIGLASS	-77.07463915	77.07463915	29.5	log_BackwardDetBank	matrixE13	dead	244
/musr/command	construct	tubs	CurveB45	27	32	10.4	90	90	G4_PLEXIGLASS	-60.5571554	90.63018774	29.5	log_BackwardDetBank	matrixE12	dead	245
/musr/command	construct	tubs	CurveB46	27	32	10.4	90	90	G4_PLEXIGLASS	-41.71249413	100.702869	29.5	log_BackwardDetBank	matrixE11	dead	246
/musr/command	construct	tubs	CurveB47	27	32	10.4	90	90	G4_PLEXIGLASS	-21.2648451	106.9055956	29.5	log_BackwardDetBank	matrixE10	dead	247
#
/musr/command	construct	box	GuideB48	10.4	218	2.5	G4_PLEXIGLASS	0	138.5	247.5	log_BackwardDetBank	matrixE01	dead	348
/musr/command	construct	box	GuideB49	10.4	218	2.5	G4_PLEXIGLASS	27.0200096	135.8387613	247.5	log_BackwardDetBank	matrixE32	dead	349
/musr/command	construct	box	GuideB50	10.4	218	2.5	G4_PLEXIGLASS	53.00165538	127.9573153	247.5	log_BackwardDetBank	matrixE31	dead	350
/musr/command	construct	box	GuideB51	10.4	218	2.5	G4_PLEXIGLASS	76.94647727	115.1585413	247.5	log_BackwardDetBank	matrixE30	dead	351
/musr/command	construct	box	GuideB52	10.4	218	2.5	G4_PLEXIGLASS	97.93428919	97.93428919	247.5	log_BackwardDetBank	matrixE29	dead	352
/musr/command	construct	box	GuideB53	10.4	218	2.5	G4_PLEXIGLASS	115.1585413	76.94647727	247.5	log_BackwardDetBank	matrixE28	dead	353
/musr/command	construct	box	GuideB54	10.4	218	2.5	G4_PLEXIGLASS	127.9573153	53.00165538	247.5	log_BackwardDetBank	matrixE27	dead	354
/musr/command	construct	box	GuideB55	10.4	218	2.5	G4_PLEXIGLASS	135.8387613	27.0200096	247.5	log_BackwardDetBank	matrixE26	dead	355
/musr/command	construct	box	GuideB56	10.4	218	2.5	G4_PLEXIGLASS	138.5	8.48E-15	247.5	log_BackwardDetBank	matrixE25	dead	356
/musr/command	construct	box	GuideB57	10.4	218	2.5	G4_PLEXIGLASS	135.8387613	-27.0200096	247.5	log_BackwardDetBank	matrixE24	dead	357
/musr/command	construct	box	GuideB58	10.4	218	2.5	G4_PLEXIGLASS	127.9573153	-53.00165538	247.5	log_BackwardDetBank	matrixE23	dead	358
/musr/command	construct	box	GuideB59	10.4	218	2.5	G4_PLEXIGLASS	115.1585413	-76.94647727	247.5	log_BackwardDetBank	matrixE22	dead	359
/musr/command	construct	box	GuideB60	10.4	218	2.5	G4_PLEXIGLASS	97.93428919	-97.93428919	247.5	log_BackwardDetBank	matrixE21	dead	360
/musr/command	construct	box	GuideB61	10.4	218	2.5	G4_PLEXIGLASS	76.94647727	-115.1585413	247.5	log_BackwardDetBank	matrixE20	dead	361
/musr/command	construct	box	GuideB62	10.4	218	2.5	G4_PLEXIGLASS	53.00165538	-127.9573153	247.5	log_BackwardDetBank	matrixE19	dead	362
/musr/command	construct	box	GuideB63	10.4	218	2.5	G4_PLEXIGLASS	27.0200096	-135.8387613	247.5	log_BackwardDetBank	matrixE18	dead	363
/musr/command	construct	box	GuideB64	10.4	218	2.5	G4_PLEXIGLASS	1.70E-14	-138.5	247.5	log_BackwardDetBank	matrixE17	dead	364
/musr/command	construct	box	GuideB33	10.4	218	2.5	G4_PLEXIGLASS	-27.0200096	-135.8387613	247.5	log_BackwardDetBank	matrixE16	dead	333
/musr/command	construct	box	GuideB34	10.4	218	2.5	G4_PLEXIGLASS	-53.00165538	-127.9573153	247.5	log_BackwardDetBank	matrixE15	dead	334
/musr/command	construct	box	GuideB35	10.4	218	2.5	G4_PLEXIGLASS	-76.94647727	-115.1585413	247.5	log_BackwardDetBank	matrixE14	dead	335
/musr/command	construct	box	GuideB36	10.4	218	2.5	G4_PLEXIGLASS	-97.93428919	-97.93428919	247.5	log_BackwardDetBank	matrixE13	dead	336
/musr/command	construct	box	GuideB37	10.4	218	2.5	G4_PLEXIGLASS	-115.1585413	-76.94647727	247.5	log_BackwardDetBank	matrixE12	dead	337
/musr/command	construct	box	GuideB38	10.4	218	2.5	G4_PLEXIGLASS	-127.9573153	-53.00165538	247.5	log_BackwardDetBank	matrixE11	dead	338
/musr/command	construct	box	GuideB39	10.4	218	2.5	G4_PLEXIGLASS	-135.8387613	-27.0200096	247.5	log_BackwardDetBank	matrixE10	dead	339
/musr/command	construct	box	GuideB40	10.4	218	2.5	G4_PLEXIGLASS	-138.5	-2.55E-14	247.5	log_BackwardDetBank	matrixE09	dead	340
/musr/command	construct	box	GuideB41	10.4	218	2.5	G4_PLEXIGLASS	-135.8387613	27.0200096	247.5	log_BackwardDetBank	matrixE08	dead	341
/musr/command	construct	box	GuideB42	10.4	218	2.5	G4_PLEXIGLASS	-127.9573153	53.00165538	247.5	log_BackwardDetBank	matrixE07	dead	342
/musr/command	construct	box	GuideB43	10.4	218	2.5	G4_PLEXIGLASS	-115.1585413	76.94647727	247.5	log_BackwardDetBank	matrixE06	dead	343
/musr/command	construct	box	GuideB44	10.4	218	2.5	G4_PLEXIGLASS	-97.93428919	97.93428919	247.5	log_BackwardDetBank	matrixE05	dead	344
/musr/command	construct	box	GuideB45	10.4	218	2.5	G4_PLEXIGLASS	-76.94647727	115.1585413	247.5	log_BackwardDetBank	matrixE04	dead	345
/musr/command	construct	box	GuideB46	10.4	218	2.5	G4_PLEXIGLASS	-53.00165538	127.9573153	247.5	log_BackwardDetBank	matrixE03	dead	346
/musr/command	construct	box	GuideB47	10.4	218	2.5	G4_PLEXIGLASS	-27.0200096	135.8387613	247.5	log_BackwardDetBank	matrixE02	dead	347
#
# backward det tank continuation beyond magnet. Ends at 666 (det) or 745 world
# option on pumped or at atm here too
/musr/command construct tubs BackwardDetExtn 127 136 98.5 0 360 G4_Al 0 0 643.5 log_World norot dead 190
/musr/command construct tubs BackwardDetExtnFill 0 127 98.5 0 360 G4_Galactic 0 0 643.5 log_World norot dead -5
/musr/command construct tubs BackwardDetFlange 136 235 10 0 360 G4_Al 0 0 735 log_World norot dead 191
/musr/command construct tubs BackwardDetFlangeFill 0 136 1.5 0 360 G4_Galactic 0 0 743.5 log_World norot dead -6
# Hall probe carrier plates, 620mm in from ends = 125 at outer face. 46 in Det coords
/musr/command arrayDef HallCarrierZ  6 -32 -26 -26 -8  -8   0
/musr/command arrayDef HallCarrierRi 6  36  36  81 81  81  81
/musr/command arrayDef HallCarrierRo 6  86  86  86 86 126 126
/musr/command construct polyconeA ForwardHall  0 360 6 HallCarrierZ HallCarrierRi HallCarrierRo G4_Al 0 0 -125 log_SCMagnetBore matrix180y dead 155
/musr/command construct polyconeA BackwardHall 0 360 6 HallCarrierZ HallCarrierRi HallCarrierRo G4_Al 0 0  125 log_SCMagnetBore norot      dead 175
# "instrumentation flange" with Hall probe and vacuum ports, world z=745 to 945
/musr/command construct tubs InstFlangePipe 165 178 100 0 360 G4_Al 0 0 845 log_World norot dead 192
/musr/command construct tubs InstFlangeF1 178 212 10 0 360 G4_Al 0 0 755 log_World norot dead 193
/musr/command construct tubs InstFlangeF2 178 325 10 0 360 G4_Al 0 0 935 log_World norot dead 194
/musr/command construct tubs InstFlangeFill 0 165 100 0 360 G4_Galactic 0 0 845 log_World norot dead -7
# Flypast tank z=945 to 1825 inclusive (guess: drawings not available). Pipe 945-1790 Flange/end 1790-1825
/musr/command construct tubs FlypastTank 265 275 422.5 0 360 G4_Al 0 0 1367.5 log_World norot dead 195
/musr/command construct tubs FlypastTankFill 0 265 422.5 0 360 G4_Galactic 0 0 1367.5 log_World norot dead -8
/musr/command construct tubs FlypastTankEndPlate 0 275 17.5 0 360 G4_Al 0 0 1807.5 log_World norot dead 199
#
##---------------------------------------------------------
#/musr/command logicalVolumeToBeReweighted mu log_pbCollimator_1  6
#/musr/command logicalVolumeToBeReweighted mu log_pbCollimator_2  5
#/musr/command logicalVolumeToBeReweighted mu log_activeCollim    4
##---------------------------------------------------------
/musr/command visattributes log_World visible
/musr/command visattributes log_SCMagnetBody red
/musr/command visattributes log_ForwardDetBank green
/musr/command visattributes log_BackwardDetBank green
/musr/command visattributes ForwardDetBank green
#/musr/command visattributes SquareSamplePlate visible
#/musr/command visattributes beampipeshell visible
#/musr/command visattributes beampipeflange visible
#/musr/command visattributes beampipewindow visible
#/musr/command visattributes M0 visible
#/musr/command visattributes GPDmHolder visible
/musr/command visattributes log_BeamPipeWindow invisible
/musr/command visattributes log_target invisible
/musr/command visattributes log_BackwardHousingBore invisible
#/musr/command visattributes log_ScintB38 green
#/musr/command visattributes log_CurveB38 green
#/musr/command visattributes log_GuideB38 green
#/musr/command visattributes G4_PLASTIC_SC_VINYLTOLUENE red
#/musr/command visattributes G4_Pb invisible
/musr/command visattributes log_CCRHotFlange RA_style
/musr/command visattributes log_CCRHotDisc RA_style
/musr/command visattributes log_CCRColdDisc RA_style
/musr/command visattributes log_CCRColdRod RA_style
/musr/command visattributes G4_He red
#
####################################################################################
#########################  M A G N E T I C     F I E L D  #########################
###################################################################################
# Set magnetic field  (set field intensity in T and sigma in mm)
# syntax for magneticfield:  fromfile filename fieldValue
#                            uniform  fieldValue         
#                            gaussian fieldValue sigma
#                            
# for HiFi, offset the field to Z=-300mm so the "anchor" point is in the beam pipe
# allows arbitrary stuff to be at global (0,0,0)
# field scan...
#/musr/command globalfield centralSolenoidField 0. 0. -300. fromfile 2D HiFi_2D_map_offsetZ.table log_FieldOrigin 0.0 2.0 21
# or one fixed field...
/musr/command globalfield centralSolenoidField 0. 0. -300. fromfile 2D HiFi_2D_map_offsetZ.table log_FieldOrigin 5.0
# or transverse field (approximate length, centred in bore)
#/musr/command globalfield TransverseXSaddle 150. 150. 200. uniform 0 0 0 log_SCMagnetBore 0.01 0.0 0.0  0 0 0
# small steps to get spirals

####################################################################################
#########################  ELECTRIC    F I E L D  #########################
###################################################################################

#/musr/command globalfield electric_field 0. 0. -300. uniform 0. 0. 500. log_World 0. 0. 0. 0. 0. 1.0

/musr/command globalfield setparameter SetLargestAcceptableStep 10
/musr/command globalfield setparameter SetMinimumEpsilonStep 5e-5
/musr/command globalfield setparameter SetMaximumEpsilonStep 0.001
/musr/command globalfield setparameter SetDeltaOneStep 0.1
/musr/command globalfield setparameter SetDeltaIntersection 0.01
/musr/command globalfield printparameters
/musr/command globalfield printFieldValueAtPoint 0 50 -600
/musr/command globalfield printFieldValueAtPoint 0 50 -500
/musr/command globalfield printFieldValueAtPoint 0 50 -400
/musr/command globalfield printFieldValueAtPoint 0 50 -300
/musr/command globalfield printFieldValueAtPoint 0 50 -200
/musr/command globalfield printFieldValueAtPoint 0 50 -100
/musr/command globalfield printFieldValueAtPoint 0 50 0
/musr/command globalfield printFieldValueAtPoint 0 50 100
/musr/command globalfield printFieldValueAtPoint 0 50 200
/musr/command globalfield printFieldValueAtPoint 0 50 300

###################################################################################
#########################  P H Y S I C S      P R O C E S S E S  ##################
###################################################################################
# Geant 4.9.4
/musr/command process addDiscreteProcess gamma G4PhotoElectricEffect
/musr/command process addDiscreteProcess gamma G4ComptonScattering
/musr/command process addDiscreteProcess gamma G4GammaConversion
/musr/command process addDiscreteProcess gamma G4RayleighScattering
/musr/command process addProcess         e-    G4eMultipleScattering    -1  1  1
/musr/command process addProcess         e-    G4eIonisation            -1  2  2
/musr/command process addProcess         e-    G4eBremsstrahlung        -1  3  3
/musr/command process addProcess         e+    G4eMultipleScattering    -1  1  1
/musr/command process addProcess         e+    G4eIonisation            -1  2  2
/musr/command process addProcess         e+    G4eBremsstrahlung        -1  3  3
/musr/command process addProcess         e+    G4eplusAnnihilation       0 -1  4
/musr/command process addProcess         mu-   G4MuMultipleScattering   -1  1  1
/musr/command process addProcess         mu-   G4MuIonisation           -1  2  2
/musr/command process addProcess         mu-   G4MuBremsstrahlung       -1  3  3
/musr/command process addProcess         mu-   G4MuPairProduction       -1  4  4
/musr/command process addProcess         mu+   G4MuMultipleScattering   -1  1  1
/musr/command process addProcess         mu+   G4MuIonisation           -1  2  2
/musr/command process addProcess         mu+   G4MuBremsstrahlung       -1  3  3
/musr/command process addProcess         mu+   G4MuPairProduction       -1  4  4
#
#/home/install/geant4.9.3/source/processes/electromagnetic/utils/src/G4EnergyLossMessenger.cc
######## /process/msc/StepLimit Minimal | UseDistanceToBoundary | UseSafety 
/process/msc/StepLimit UseSafety
#/process/msc/LateralDisplacement
/process/msc/RangeFactor 0.04
/process/msc/GeomFactor 2.5
#/process/msc/FactorForAngleLimit
/process/msc/Skin 3.0
#/process/msc/ThetaLimit 0.2 rad
###################################################################################
##################  S O M E   O T H E R    P A R A M E T E R S   ##################
###################################################################################
# Store all events into the ROOT tree or just the interesting ones ? (true is default)
/musr/command storeOnlyEventsWithHits false
# Set the minimum time separation between two subsequent signals in the same detector (in ns)
/musr/command signalSeparationTime 10
#
/musr/run/howOftenToPrintEvent 1000
/musr/command maximumRunTimeAllowed 220000
/musr/run/randomOption 1
#/musr/command killAllNeutrinos false
###################################################################################
#########################   R O O T     O U T P U T  ##############################
###################################################################################
/musr/command rootOutput det_VvvKine       off
/musr/command rootOutput det_VvvX          off
/musr/command rootOutput det_VvvY          off
/musr/command rootOutput det_VvvZ          off
/musr/command rootOutput det_VvvVolID      off
/musr/command rootOutput det_VvvProcID     off
/musr/command rootOutput det_VvvTrackID    off
/musr/command rootOutput det_VvvParticleID off
/musr/command rootOutput nOptPhot          off
/musr/command rootOutput odet_ID           off
/musr/command rootOutput odet_nPhot        off
/musr/command rootOutput odet_timeFirst    off
/musr/command rootOutput odet_timeA        off
/musr/command rootOutput odet_timeB        off
/musr/command rootOutput odet_timeC        off
/musr/command rootOutput odet_timeD        off
/musr/command rootOutput odet_timeE        off
/musr/command rootOutput odet_timeLast     off
###################################################################################
#########################  V I S U A L I S A T I O N ##############################
###################################################################################
/vis/disable

#/control/execute vis.mac

#/control/execute visDawn201.mac
#/control/execute visVRML.mac
###################################################################################
######################### P A R T I C L E   G U N #################################
###################################################################################
#
# steering effects of:
# EMU (4.5kG):   y=3.2 mm, a=-1.13 deg, Y0=3.2-1200*tan(-1.13deg)=26.8697
# MUSR (L, 3kG): y=1.83, a=-0.066,  Y0=3.2123
# MUSR (T, 3kG): y=0.31, a=+0.165,  Y0=-3.1458
# then:
# /gun/vertex 0 Y0 -1200 mm
# /gun/tilt 0 a 0

#
/gun/vertex 0 0 -1200 mm
/gun/vertexsigma 25 50 0 mm
/gun/primaryparticle mu+
#---/gun/vertexboundary: rMaxAllowed, zMinAllowed, zMaxAllowed
/gun/vertexboundary 120 -1300 -1100 mm
/gun/momentum 28.63 MeV
# sigma = 3%  ==> sigma 27*0.03 = 0.81
# special for high freq precession, need monochromatic beam
/gun/momentumsmearing 0.66 MeV
#---/gun/momentumboundary: pMinAllowed, pMaxAllowed, dummy
#/gun/momentumboundary 20 40 0 MeV
#---/gun/tilt: xangle, yangle, dummy
/gun/tilt 0  0.0 0.00 deg
#---/gun/tiltsigma: xangleSigma, yangleSigma, dummy  (1 degree on 1 meter ~ 17mm)
/gun/tiltsigma 0.4 0.4 0 deg
# focal length 1200mm so 1mm off = tan-1(1/1200) = 0.04775
/gun/pitch 0.04775 deg
/gun/muonPolarizVector 0 0 1
/gun/starttimesigma 35 ns
#---/gun/decaytimelimits:  decayMin, decayMax, decayTime
/gun/decaytimelimits -1 -1 2197.03 ns
###################################################################################
########################  B E A M    O N  #########################################
###################################################################################
#/run/beamOn 8000000
/run/beamOn 100000
#/run/beamOn 10

```


</details>


<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/a69d9c56-ca58-4b06-8a4a-87d1284fca8d" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/80e661d9-44ae-4fcf-8fb5-54a2c7644dbb" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/6191fc7c-fb38-4050-a757-9cd70ba40262" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/83356653-e312-4aaa-a50b-0332313acae2" />


### 60123 

* 290 mm cell 12 mm radius 
* 1 bar 290 K helium 
* 3 mm PEEK cell walls and cell end 

<details>


<summary>60123.mac</summary>


```
#-----------------------------------------------------------------------
# Macro file for HiFi instrument simulation, reference version (JSL)
# version 60053 with full detector geom, Al degrader and SiC sample for laser expt 1710134 in May 2017, zero field, norm pol
# modified for Ti cell window and Al degrader June 2018 60080
# main bore at vacuum (G4_Galactic) or at atmosphere (G4_AIR). Change the following: SCMagnetBore BackwardDetExtnFill BackwardDetFlangeFill InstFlangeFill FlypastTankFill
# based on 60051, Al range curve measured with bore at atm and rad shield off. UB1/2=21.0,21.1A, M slits=150mm
# Unless specified otherwises, the default units are mm, ns, MeV, MeV/c.
# Lines starting with star "#" are comments.

# fit to raw data (Al / diamagnetic fraction) with EndErfc() in Mantid, x axis in mg/cm2:
# A=0.082680(0.000518) B=138.793229(0.106755) C=18.800031(0.248937) D=0.063647(0.000641)
# standard density of Al (GEANT4)=2.699 g/cm3
# so B=138.8/2.699*100 =514.2 um (mean penetration), C=69.66 um (half width of spread).
# results from this sim:
# M=28 +- 1 MeV/c: B=470.350(0.017) um ,C=99.074(0.035) um
# M=29 +- 1 MeV/c: B=541.733(0.020) um ,C=108.746(0.038) um
# M=28.614 +- 0.67 MeV/c:  B=513.025(0.001)um, C=71.048(0.003) um
# M=28.63 +- 0.66 MeV/c: B=514.662(0.001)um, C=70.599(0.003) um
# M=28.63 +- 0.65 MeV/c: B=514.642(0.001), C=69.851(0.003) um
# correct beam window r=40mm instead of 30!
# M=28.63 +- 0.65 MeV/c:  B=514.386(0.001), C=70.291(0.003) um

# calibration for Si
# Al thickness     Stopping mean, width
# 400um            -0.3293        0.08325
# 100um            0.01238        0.06049
# (changed rad shield window to 12um Al)
# 120um            -0.002717      0.05831
# 120um higher stats -0.002784      0.06072

###################################################################################
#############################  G E O M E T R Y  ###################################
###################################################################################
# Numbering: note UNIQUE
# -100: World (air = beamline area)
# -1 - -99: other Vacuum spaces
# 1-64: Detectors
# 100: Sample
# 110-119 Sample cell, etc
# 120-129 Cryostat inc Rad Shields
# 130,131 Magnet (solid) and its st. steel cruciform pipe
# 150-155 Forward detector bank
# 160-162 Beam pipe and window
# 170-175 Backward detector bank
# 190-193 & 199 Backward pipes and Flypast
# 201-264 Light guide curves
# 301-364 Light guide straights
# ROTATION MATRIXES:
/musr/command rotation matrix180y 0 1 0 180
/musr/command rotation matrix90y 0 1 0 90
/musr/command rotation matrix45y 0 1 0 45
/musr/command rotation matrix111 1 1 1 -120
# detector segments are at increments of 360/32=11.25 deg
# forward bank: "1" at the bottom and going round anticlockwise looking upstream
# to edit these tables easily copy into Excel and paste back
/musr/command	rotation	matrixE01	-180	-90	0
/musr/command	rotation	matrixE02	-168.75	-90	0
/musr/command	rotation	matrixE03	-157.5	-90	0
/musr/command	rotation	matrixE04	-146.25	-90	0
/musr/command	rotation	matrixE05	-135	-90	0
/musr/command	rotation	matrixE06	-123.75	-90	0
/musr/command	rotation	matrixE07	-112.5	-90	0
/musr/command	rotation	matrixE08	-101.25	-90	0
/musr/command	rotation	matrixE09	-90	-90	0
/musr/command	rotation	matrixE10	-78.75	-90	0
/musr/command	rotation	matrixE11	-67.5	-90	0
/musr/command	rotation	matrixE12	-56.25	-90	0
/musr/command	rotation	matrixE13	-45	-90	0
/musr/command	rotation	matrixE14	-33.75	-90	0
/musr/command	rotation	matrixE15	-22.5	-90	0
/musr/command	rotation	matrixE16	-11.25	-90	0
/musr/command	rotation	matrixE17	0	-90	0
/musr/command	rotation	matrixE18	11.25	-90	0
/musr/command	rotation	matrixE19	22.5	-90	0
/musr/command	rotation	matrixE20	33.75	-90	0
/musr/command	rotation	matrixE21	45	-90	0
/musr/command	rotation	matrixE22	56.25	-90	0
/musr/command	rotation	matrixE23	67.5	-90	0
/musr/command	rotation	matrixE24	78.75	-90	0
/musr/command	rotation	matrixE25	90	-90	0
/musr/command	rotation	matrixE26	101.25	-90	0
/musr/command	rotation	matrixE27	112.5	-90	0
/musr/command	rotation	matrixE28	123.75	-90	0
/musr/command	rotation	matrixE29	135	-90	0
/musr/command	rotation	matrixE30	146.25	-90	0
/musr/command	rotation	matrixE31	157.5	-90	0
/musr/command	rotation	matrixE32	168.75	-90	0
# array for outer surface of detector assy. Centre = central plane of scintillators themselves at +79mm world
# was 20 planes
#/musr/command	arrayDef	DetTankOuterZ	20	-25	-15	-15	-7	-7	-6	-5	9	13	13	30	36	36	466	466	481	481	663	663	666
#/musr/command	arrayDef	DetTankOuterRo	20	146	147.25	147.25	148.25	148.25	148.375	148.5	148.5	148.5	148.5	148.5	148.5	148.5	148.5	195	195	235	235	235	235
#/musr/command	arrayDef	DetTankOuterRi	20	116	116	105	105	33	32	32	32	36	87.5	87.5	93.5	127	127	127	127	127	127	145	145
# need to cut off at end of magnet (z=545 world or 466 local)
/musr/command	arrayDef	DetTankOuterZ	14	-25	-15	-15	-7	-7	-6	-5	9	13	13	30	36	36	466	
/musr/command	arrayDef	DetTankOuterRo	14	146	147.25	147.25	148.25	148.25	148.375	148.5	148.5	148.5	148.5	148.5	148.5	148.5	148.5	
/musr/command	arrayDef	DetTankOuterRi	14	116	116	105	105	33	32	32	32	36	87.5	87.5	93.5	127	127	
# array for "air filling" inside detector assy. Centre = central plane of scintillators at +79mm world
# was 12 planes
#/musr/command	arrayDef	DetTankInnerZ	12	-17	-3	-3	3	4	5	5	22	30	481	481	646
#/musr/command	arrayDef	DetTankInnerRo	12	141	144.5	144.5	146	146	146	146	146	146	146	235	235
#/musr/command	arrayDef	DetTankInnerRi	12	140	140	35	35	35	36	89	134	136	136	136	136
# cut off at 466mm
/musr/command	arrayDef	DetTankInnerZ	10	-17	-3	-3	3	4	5	5	22	30	466	
/musr/command	arrayDef	DetTankInnerRo	10	141	144.5	144.5	146	146	146	146	146	146	146	
/musr/command	arrayDef	DetTankInnerRi	10	140	140	35	35	35	36	89	134	136	136	
#
# --- WORLD VOLUME ---
/musr/command construct box  World  1000 1000 2000 G4_AIR 0 0 0 no_logical_volume norot dead -100
# --- Magnet --- with no side ports yet
# no detail of coils, etc. Magnet mean density about 1.0 g/cm2
/musr/command construct cruciform SCMagnetBody 750 100 225 545 757 G4_WATER 0 0 0 log_World norot dead 130
/musr/command construct cruciform SCMagnetTube 155 46.5 52 545 757 Steel 0 0 0 log_SCMagnetBody norot dead 131
# instrument pumped (G4_Galactic) or at atm (G4_AIR) below...
/musr/command construct cruciform SCMagnetBore 150 44.5 50 545 757 G4_Galactic 0 0 0 log_SCMagnetTube norot dead -1
# --- BEAMPIPE, flange and 50um window ---
# outer face of Det tank at 745world plus Inst flange 20 -> pipe inner end at 765
# pipe outer end at  765+12=777
/musr/command construct tubs BeamPipeExternal 76.1 82.5 116 0 360 G4_Al 0 0 -661 log_World norot dead 160
/musr/command construct tubs BeamPipeExternalFill 0 76.1 116 0 360 G4_Galactic 0 0 -661 log_World norot dead -2
/musr/command construct tubs StartingZone 0 200 611.5 0 360 G4_Galactic 0 0 -1388.5 log_World norot dead -3
# within bore. Front end of tube to 777-651=126 then flange of 12: window at 114: and 10
/musr/command arrayDef BeamPipeZ  9 -104 -126 -126 -136 -141 -141 -151 -151 -545
/musr/command arrayDef BeamPipeRi 9   40   40   51   51   56   56   66 76.1 76.1
/musr/command arrayDef BeamPipeRo 9   79   79   79   79   79 82.5 82.5 82.5 82.5
/musr/command construct polyconeA BeamPipeInternal 0 360 9 BeamPipeZ BeamPipeRi BeamPipeRo G4_Al 0 0 0 log_SCMagnetBore norot  dead 161
# beam pipe filling (vacuum) to allow most of magnet to be let up to atm
/musr/command arrayDef BeamPipeFillZ  9 -114.025 -126 -126 -136 -141 -141 -151 -151 -545
/musr/command arrayDef BeamPipeFillRi 9    0    0    0    0    0   0    0    0    0
/musr/command arrayDef BeamPipeFillRo 9   40   40   51   51   56   56   66 76.1 76.1
/musr/command construct polyconeA BeamPipeFill 0 360 9 BeamPipeFillZ BeamPipeFillRi BeamPipeFillRo G4_Galactic 0 0 0 log_SCMagnetBore norot  dead 161
# to anchor the field
/musr/command construct box  FieldOrigin  1 1 1 G4_Galactic 0 0 -300 log_BeamPipeFill norot dead -4
# beampipewindow now plain Mylar, 50 um. Assume flat!
/musr/command construct tubs BeamPipeWindow  0 40 0.025  0 360 G4_MYLAR     0 0 -114 log_SCMagnetBore norot dead 162
# --- SAMPLE and HOLDER ---
# basic version
#/musr/command construct box  SquareSamplePlate  5 5 2             G4_Al           0  0  1   log_SCMagnetBore    norot dead 110
#/musr/command construct tubs target  0 3 1 0 360             G4_Cu           0  0  -1   log_SquareSamplePlate    norot dead 100
# CCR with...
# base of Hot Stage piece at x=95.5, front of Cold flange 111.5
/musr/command construct tubs CCRHotDisc 0 23 3.5 0 360 G4_Cu -92 0 0  log_SCMagnetBore matrix90y dead 120
/musr/command construct box CCRHotFlange 21.5 23 3 G4_Cu -67 0 5 log_SCMagnetBore norot dead 121
/musr/command construct tubs CCRColdDisc 0 32 4 0 360 G4_Cu -115.5 0 0  log_SCMagnetBore matrix90y dead 122
/musr/command construct tubs CCRColdRod 0 8 100 0 360 G4_Cu -219.5 0 0  log_SCMagnetBore matrix90y dead 123
# shield (note 12um Al "kitchen" foil window)
/musr/command construct tubeWithWindows CCRRadShieldCan 39 40 95 35 120 35 120 G4_Al -25 0 0 log_SCMagnetBore matrix111 dead 124
/musr/command construct tubs CCRRadShieldWindows 40 40.012 50 0 360 G4_Al 0 0 0 log_SCMagnetBore matrix90y dead 125
#/musr/command construct tubs CCRRadShieldEnd 0 39 0.5 0 360 G4_Al 69.5 0 0 log_SCMagnetBore matrix90y dead 126
/musr/command construct tubs CCRRadShieldTube 34 40 100 0 360 G4_Al -220 0 0 log_SCMagnetBore matrix90y dead 127
# ordinary sample plate with 30mm hole, holes at x=53mm, with Si 400um wafer on front, plus Al foil (100um)
#/musr/command construct box  SquareSamplePlate  42.5 25 1             G4_Al           -17.5 0  1   log_SCMagnetBore    norot dead 110
#/musr/command construct tubs SamplePlateHole 0 15 1.0 0 360 G4_Galactic 17.5 0 0 log_SquareSamplePlate norot dead 102
#/musr/command construct box target  12.5 12.5 1.0             G4_SILICON_DIOXIDE           0  0 -1.0   log_SCMagnetBore    norot dead 100
#/musr/command construct box Degrader  25.0 25.0 0.4             G4_Al           0  0 -2.4   log_SCMagnetBore    norot dead 101

# ordinary sample plate with Ag plate on front (0.5mm)
#/musr/command construct box  SquareSamplePlate  42.5 25 1             G4_Al           -17.5 0  1   log_SCMagnetBore    norot dead 110
#/musr/command construct box  target  25 25 0.25             G4_Ag           0 0 -0.25   log_SCMagnetBore    norot dead 100
# Si wafer rotated 45deg? (matrix45y) and degraders in front
#/musr/command construct tubs target 0 25 0.5 0 360 G4_Si 0 0 0 log_SCMagnetBore norot dead 100
#/musr/command construct box FoilDegrader 30 30 0.01 G4_Ti 0 0 -20 log_SCMagnetBore norot dead 101

# flypast 10*10mm sample frame 3-SI-4106-023-00-A
# /musr/command construct box SamplePlateFlange 15 25 0.5 G4_Ag -45 0 1.5 log_SCMagnetBore norot dead 110
# /musr/command construct box SamplePlateTopEdge 14.5 1 0.5 G4_Ag -15.5 24 1.5 log_SCMagnetBore norot dead 111
# /musr/command construct box SamplePlateBottomEdge 14.5 1 0.5 G4_Ag -15.5 -24 1.5 log_SCMagnetBore norot dead 112
# /musr/command construct box SamplePlateTopBar 1 10 0.5 G4_Ag 0 15 1.5 log_SCMagnetBore norot dead 113
# /musr/command construct box SamplePlateBottomBar 1 10 0.5 G4_Ag 0 -15 1.5 log_SCMagnetBore norot dead 114
# /musr/command construct box SamplePlatePad 5 5 0.5 G4_Ag 0 0 1.5 log_SCMagnetBore norot dead 115
# /musr/command construct box target 5 5 0.5 G4_Cu 0 0 0.5 log_SCMagnetBore norot dead 100
# Liquid cell 2-SI-4106-011-00-G on 2mm Al adaptor plate (front z=0 back z=-2) cell contents -1.5 to -6.5 tube centre -3.5. Omit fill tube, stopper and screws.
# /musr/command construct box  AdaptorPlate  42.5 25 1             G4_Al           -17.5 0  1   log_SCMagnetBore    norot dead 110
# /musr/command construct box  LiqCellBack   25 25 0.75             G4_Ti           0  0  -0.75   log_SCMagnetBore    norot dead 111
# /musr/command construct tubs target  0 19 2.5 0 360             G4_BENZENE           0  0  -4   log_SCMagnetBore    norot dead 100
# /musr/command construct tubs LiqCellBarrel 19 24 2   0 360       G4_Ti            0 0 -3.5 log_SCMagnetBore    norot dead 112
# /musr/command construct tubs LiqCellFlange 19 25 0.5 0 360          G4_Ti            0 0 -6.0 log_SCMagnetBore    norot dead 113
# /musr/command construct tubs LiqCellWindow 0 25 0.05  0 360          G4_Ti            0 0 -6.55 log_SCMagnetBore    norot dead 114
# /musr/command construct tubs LiqCellBezel 19 25 0.5   0 360       G4_Ti            0 0 -7.10 log_SCMagnetBore    norot dead 115

# laser/solid cell, approximate
# SiC sample 0.33mm, Al window/degrader 0.35mm
#/musr/command material SiC 3.21 2 Si 1 C 1
#/musr/command construct tubs CellDegrader 0 25 0.095 0 360  G4_Al  0 0 -3.0 log_SCMagnetBore norot dead 114
#/musr/command construct tubs CellMuonWindow 0 25 0.050 0 360  G4_Ti  0 0 -2.0 log_SCMagnetBore norot dead 114
#/musr/command construct tubs target 0 25 0.165 0 360  SiC  0 0 0 log_SCMagnetBore norot dead 100
#/musr/command construct tubs LaserWindow 0 25 3.0 0 360  G4_SILICON_DIOXIDE  0 0 4.0 log_SCMagnetBore norot dead 100

/musr/command construct tubs CellDegrader 0 20 0.325 0 360  G4_MYLAR  0 0 -111 log_SCMagnetBore norot dead 114
/musr/command construct tubs Electrode 0 20 0.05 0 360  G4_Al  0 0 -110 log_SCMagnetBore norot dead 113

/musr/command material He 1.6e-4 1 He 1
/musr/command material PEEK 1.32 3 C 19 H 12 O 3 

/musr/command construct tubs gas_cell 0 12 145 0 360 He 0 0 50 log_SCMagnetBore norot dead 100 
/musr/command construct tubs gas_cell_walls 12 15 145 0 360 PEEK 0 0 50 log_SCMagnetBore norot dead 111
/musr/command construct tubs gas_cell_end 0 15 1.5 0 360 PEEK 0 0 210 log_SCMagnetBore norot dead 112 

# ---f
# detector banks:
# degrader 5mm thick. Inner radius 32mm outer 109mm. Face nearest detectors at +-72mm. This model excludes outer flange
/musr/command construct tubs  ForwardDetDegrader 32 109 2.5 0 360 Brass 0 0 -69.49 log_SCMagnetBore norot dead 156
/musr/command construct tubs BackwardDetDegrader 32 109 2.5 0 360 Brass 0 0  69.49 log_SCMagnetBore norot dead 176

# solid Al block (polycone), containing air space (another polycone), in turn containing scintillators (trapezoids, etc)
# forward detector bank
/musr/command construct polyconeA ForwardDetAssy 0 360 14 DetTankOuterZ DetTankOuterRi DetTankOuterRo G4_Al 0 0 -79 log_SCMagnetBore matrix180y dead 150
/musr/command construct polyconeA ForwardDetBank 0 360 10 DetTankInnerZ DetTankInnerRi DetTankInnerRo G4_AIR 0 0 0 log_ForwardDetAssy norot dead 151
# --- SCINTILLATOR --- check dimensions, has overlap!
/musr/command	construct	trd	ScintF1	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	0	-72	0	log_ForwardDetBank	matrixE01	musr/ScintSD	1
/musr/command	construct	trd	ScintF32	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	14.04650319	-70.61654019	0	log_ForwardDetBank	matrixE02	musr/ScintSD	32
/musr/command	construct	trd	ScintF31	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	27.55320713	-66.51932634	0	log_ForwardDetBank	matrixE03	musr/ScintSD	31
/musr/command	construct	trd	ScintF30	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	40.00105678	-59.86581209	0	log_ForwardDetBank	matrixE04	musr/ScintSD	30
/musr/command	construct	trd	ScintF29	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	50.91168825	-50.91168825	0	log_ForwardDetBank	matrixE05	musr/ScintSD	29
/musr/command	construct	trd	ScintF28	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	59.86581209	-40.00105678	0	log_ForwardDetBank	matrixE06	musr/ScintSD	28
/musr/command	construct	trd	ScintF27	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	66.51932634	-27.55320713	0	log_ForwardDetBank	matrixE07	musr/ScintSD	27
/musr/command	construct	trd	ScintF26	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	70.61654019	-14.04650319	0	log_ForwardDetBank	matrixE08	musr/ScintSD	26
/musr/command	construct	trd	ScintF25	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	72	-4.41E-15	0	log_ForwardDetBank	matrixE09	musr/ScintSD	25
/musr/command	construct	trd	ScintF24	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	70.61654019	14.04650319	0	log_ForwardDetBank	matrixE10	musr/ScintSD	24
/musr/command	construct	trd	ScintF23	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	66.51932634	27.55320713	0	log_ForwardDetBank	matrixE11	musr/ScintSD	23
/musr/command	construct	trd	ScintF22	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	59.86581209	40.00105678	0	log_ForwardDetBank	matrixE12	musr/ScintSD	22
/musr/command	construct	trd	ScintF21	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	50.91168825	50.91168825	0	log_ForwardDetBank	matrixE13	musr/ScintSD	21
/musr/command	construct	trd	ScintF20	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	40.00105678	59.86581209	0	log_ForwardDetBank	matrixE14	musr/ScintSD	20
/musr/command	construct	trd	ScintF19	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	27.55320713	66.51932634	0	log_ForwardDetBank	matrixE15	musr/ScintSD	19
/musr/command	construct	trd	ScintF18	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	14.04650319	70.61654019	0	log_ForwardDetBank	matrixE16	musr/ScintSD	18
/musr/command	construct	trd	ScintF17	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	8.82E-15	72	0	log_ForwardDetBank	matrixE17	musr/ScintSD	17
/musr/command	construct	trd	ScintF16	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-14.04650319	70.61654019	0	log_ForwardDetBank	matrixE18	musr/ScintSD	16
/musr/command	construct	trd	ScintF15	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-27.55320713	66.51932634	0	log_ForwardDetBank	matrixE19	musr/ScintSD	15
/musr/command	construct	trd	ScintF14	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-40.00105678	59.86581209	0	log_ForwardDetBank	matrixE20	musr/ScintSD	14
/musr/command	construct	trd	ScintF13	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-50.91168825	50.91168825	0	log_ForwardDetBank	matrixE21	musr/ScintSD	13
/musr/command	construct	trd	ScintF12	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-59.86581209	40.00105678	0	log_ForwardDetBank	matrixE22	musr/ScintSD	12
/musr/command	construct	trd	ScintF11	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-66.51932634	27.55320713	0	log_ForwardDetBank	matrixE23	musr/ScintSD	11
/musr/command	construct	trd	ScintF10	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-70.61654019	14.04650319	0	log_ForwardDetBank	matrixE24	musr/ScintSD	10
/musr/command	construct	trd	ScintF9	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-72	1.32E-14	0	log_ForwardDetBank	matrixE25	musr/ScintSD	9
/musr/command	construct	trd	ScintF8	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-70.61654019	-14.04650319	0	log_ForwardDetBank	matrixE26	musr/ScintSD	8
/musr/command	construct	trd	ScintF7	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-66.51932634	-27.55320713	0	log_ForwardDetBank	matrixE27	musr/ScintSD	7
/musr/command	construct	trd	ScintF6	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-59.86581209	-40.00105678	0	log_ForwardDetBank	matrixE28	musr/ScintSD	6
/musr/command	construct	trd	ScintF5	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-50.91168825	-50.91168825	0	log_ForwardDetBank	matrixE29	musr/ScintSD	5
/musr/command	construct	trd	ScintF4	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-40.00105678	-59.86581209	0	log_ForwardDetBank	matrixE30	musr/ScintSD	4
/musr/command	construct	trd	ScintF3	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-27.55320713	-66.51932634	0	log_ForwardDetBank	matrixE31	musr/ScintSD	3
/musr/command	construct	trd	ScintF2	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-14.04650319	-70.61654019	0	log_ForwardDetBank	matrixE32	musr/ScintSD	2
# curved light guide ends cross section 20.8*5, r=27 inner
/musr/command	construct	tubs	CurveF17	27	32	10.4	90	90	G4_PLEXIGLASS	0	109	29.5	log_ForwardDetBank	matrixE09	dead	217
/musr/command	construct	tubs	CurveF18	27	32	10.4	90	90	G4_PLEXIGLASS	21.2648451	106.9055956	29.5	log_ForwardDetBank	matrixE08	dead	218
/musr/command	construct	tubs	CurveF19	27	32	10.4	90	90	G4_PLEXIGLASS	41.71249413	100.702869	29.5	log_ForwardDetBank	matrixE07	dead	219
/musr/command	construct	tubs	CurveF20	27	32	10.4	90	90	G4_PLEXIGLASS	60.5571554	90.63018774	29.5	log_ForwardDetBank	matrixE06	dead	220
/musr/command	construct	tubs	CurveF21	27	32	10.4	90	90	G4_PLEXIGLASS	77.07463915	77.07463915	29.5	log_ForwardDetBank	matrixE05	dead	221
/musr/command	construct	tubs	CurveF22	27	32	10.4	90	90	G4_PLEXIGLASS	90.63018774	60.5571554	29.5	log_ForwardDetBank	matrixE04	dead	222
/musr/command	construct	tubs	CurveF23	27	32	10.4	90	90	G4_PLEXIGLASS	100.702869	41.71249413	29.5	log_ForwardDetBank	matrixE03	dead	223
/musr/command	construct	tubs	CurveF24	27	32	10.4	90	90	G4_PLEXIGLASS	106.9055956	21.2648451	29.5	log_ForwardDetBank	matrixE02	dead	224
/musr/command	construct	tubs	CurveF25	27	32	10.4	90	90	G4_PLEXIGLASS	109	6.68E-15	29.5	log_ForwardDetBank	matrixE01	dead	225
/musr/command	construct	tubs	CurveF26	27	32	10.4	90	90	G4_PLEXIGLASS	106.9055956	-21.2648451	29.5	log_ForwardDetBank	matrixE32	dead	226
/musr/command	construct	tubs	CurveF27	27	32	10.4	90	90	G4_PLEXIGLASS	100.702869	-41.71249413	29.5	log_ForwardDetBank	matrixE31	dead	227
/musr/command	construct	tubs	CurveF28	27	32	10.4	90	90	G4_PLEXIGLASS	90.63018774	-60.5571554	29.5	log_ForwardDetBank	matrixE30	dead	228
/musr/command	construct	tubs	CurveF29	27	32	10.4	90	90	G4_PLEXIGLASS	77.07463915	-77.07463915	29.5	log_ForwardDetBank	matrixE29	dead	229
/musr/command	construct	tubs	CurveF30	27	32	10.4	90	90	G4_PLEXIGLASS	60.5571554	-90.63018774	29.5	log_ForwardDetBank	matrixE28	dead	230
/musr/command	construct	tubs	CurveF31	27	32	10.4	90	90	G4_PLEXIGLASS	41.71249413	-100.702869	29.5	log_ForwardDetBank	matrixE27	dead	231
/musr/command	construct	tubs	CurveF32	27	32	10.4	90	90	G4_PLEXIGLASS	21.2648451	-106.9055956	29.5	log_ForwardDetBank	matrixE26	dead	232
/musr/command	construct	tubs	CurveF01	27	32	10.4	90	90	G4_PLEXIGLASS	1.34E-14	-109	29.5	log_ForwardDetBank	matrixE25	dead	201
/musr/command	construct	tubs	CurveF02	27	32	10.4	90	90	G4_PLEXIGLASS	-21.2648451	-106.9055956	29.5	log_ForwardDetBank	matrixE24	dead	202
/musr/command	construct	tubs	CurveF03	27	32	10.4	90	90	G4_PLEXIGLASS	-41.71249413	-100.702869	29.5	log_ForwardDetBank	matrixE23	dead	203
/musr/command	construct	tubs	CurveF04	27	32	10.4	90	90	G4_PLEXIGLASS	-60.5571554	-90.63018774	29.5	log_ForwardDetBank	matrixE22	dead	204
/musr/command	construct	tubs	CurveF05	27	32	10.4	90	90	G4_PLEXIGLASS	-77.07463915	-77.07463915	29.5	log_ForwardDetBank	matrixE21	dead	205
/musr/command	construct	tubs	CurveF06	27	32	10.4	90	90	G4_PLEXIGLASS	-90.63018774	-60.5571554	29.5	log_ForwardDetBank	matrixE20	dead	206
/musr/command	construct	tubs	CurveF07	27	32	10.4	90	90	G4_PLEXIGLASS	-100.702869	-41.71249413	29.5	log_ForwardDetBank	matrixE19	dead	207
/musr/command	construct	tubs	CurveF08	27	32	10.4	90	90	G4_PLEXIGLASS	-106.9055956	-21.2648451	29.5	log_ForwardDetBank	matrixE18	dead	208
/musr/command	construct	tubs	CurveF09	27	32	10.4	90	90	G4_PLEXIGLASS	-109	-2.00E-14	29.5	log_ForwardDetBank	matrixE17	dead	209
/musr/command	construct	tubs	CurveF10	27	32	10.4	90	90	G4_PLEXIGLASS	-106.9055956	21.2648451	29.5	log_ForwardDetBank	matrixE16	dead	210
/musr/command	construct	tubs	CurveF11	27	32	10.4	90	90	G4_PLEXIGLASS	-100.702869	41.71249413	29.5	log_ForwardDetBank	matrixE15	dead	211
/musr/command	construct	tubs	CurveF12	27	32	10.4	90	90	G4_PLEXIGLASS	-90.63018774	60.5571554	29.5	log_ForwardDetBank	matrixE14	dead	212
/musr/command	construct	tubs	CurveF13	27	32	10.4	90	90	G4_PLEXIGLASS	-77.07463915	77.07463915	29.5	log_ForwardDetBank	matrixE13	dead	213
/musr/command	construct	tubs	CurveF14	27	32	10.4	90	90	G4_PLEXIGLASS	-60.5571554	90.63018774	29.5	log_ForwardDetBank	matrixE12	dead	214
/musr/command	construct	tubs	CurveF15	27	32	10.4	90	90	G4_PLEXIGLASS	-41.71249413	100.702869	29.5	log_ForwardDetBank	matrixE11	dead	215
/musr/command	construct	tubs	CurveF16	27	32	10.4	90	90	G4_PLEXIGLASS	-21.2648451	106.9055956	29.5	log_ForwardDetBank	matrixE10	dead	216

# light guides overall length 557 from curve centres. Now sliced off at end of magnet (z=545w, 466d) instead of ending at 586.5d. Start 29.5 end 465.5 L/2=218 c=247.5
/musr/command	construct	box	GuideF17	10.4	218	2.5	G4_PLEXIGLASS	0	138.5	247.5	log_ForwardDetBank	matrixE01	dead	317
/musr/command	construct	box	GuideF18	10.4	218	2.5	G4_PLEXIGLASS	27.0200096	135.8387613	247.5	log_ForwardDetBank	matrixE32	dead	318
/musr/command	construct	box	GuideF20	10.4	218	2.5	G4_PLEXIGLASS	76.94647727	115.1585413	247.5	log_ForwardDetBank	matrixE30	dead	320
/musr/command	construct	box	GuideF21	10.4	218	2.5	G4_PLEXIGLASS	97.93428919	97.93428919	247.5	log_ForwardDetBank	matrixE29	dead	321
/musr/command	construct	box	GuideF22	10.4	218	2.5	G4_PLEXIGLASS	115.1585413	76.94647727	247.5	log_ForwardDetBank	matrixE28	dead	322
/musr/command	construct	box	GuideF23	10.4	218	2.5	G4_PLEXIGLASS	127.9573153	53.00165538	247.5	log_ForwardDetBank	matrixE27	dead	323
/musr/command	construct	box	GuideF24	10.4	218	2.5	G4_PLEXIGLASS	135.8387613	27.0200096	247.5	log_ForwardDetBank	matrixE26	dead	324
/musr/command	construct	box	GuideF25	10.4	218	2.5	G4_PLEXIGLASS	138.5	8.48E-15	247.5	log_ForwardDetBank	matrixE25	dead	325
/musr/command	construct	box	GuideF26	10.4	218	2.5	G4_PLEXIGLASS	135.8387613	-27.0200096	247.5	log_ForwardDetBank	matrixE24	dead	326
/musr/command	construct	box	GuideF27	10.4	218	2.5	G4_PLEXIGLASS	127.9573153	-53.00165538	247.5	log_ForwardDetBank	matrixE23	dead	327
/musr/command	construct	box	GuideF28	10.4	218	2.5	G4_PLEXIGLASS	115.1585413	-76.94647727	247.5	log_ForwardDetBank	matrixE22	dead	328
/musr/command	construct	box	GuideF29	10.4	218	2.5	G4_PLEXIGLASS	97.93428919	-97.93428919	247.5	log_ForwardDetBank	matrixE21	dead	329
/musr/command	construct	box	GuideF30	10.4	218	2.5	G4_PLEXIGLASS	76.94647727	-115.1585413	247.5	log_ForwardDetBank	matrixE20	dead	330
/musr/command	construct	box	GuideF31	10.4	218	2.5	G4_PLEXIGLASS	53.00165538	-127.9573153	247.5	log_ForwardDetBank	matrixE19	dead	331
/musr/command	construct	box	GuideF32	10.4	218	2.5	G4_PLEXIGLASS	27.0200096	-135.8387613	247.5	log_ForwardDetBank	matrixE18	dead	332
/musr/command	construct	box	GuideF01	10.4	218	2.5	G4_PLEXIGLASS	1.70E-14	-138.5	247.5	log_ForwardDetBank	matrixE17	dead	301
/musr/command	construct	box	GuideF02	10.4	218	2.5	G4_PLEXIGLASS	-27.0200096	-135.8387613	247.5	log_ForwardDetBank	matrixE16	dead	302
/musr/command	construct	box	GuideF03	10.4	218	2.5	G4_PLEXIGLASS	-53.00165538	-127.9573153	247.5	log_ForwardDetBank	matrixE15	dead	303
/musr/command	construct	box	GuideF04	10.4	218	2.5	G4_PLEXIGLASS	-76.94647727	-115.1585413	247.5	log_ForwardDetBank	matrixE14	dead	304
/musr/command	construct	box	GuideF05	10.4	218	2.5	G4_PLEXIGLASS	-97.93428919	-97.93428919	247.5	log_ForwardDetBank	matrixE13	dead	305
/musr/command	construct	box	GuideF06	10.4	218	2.5	G4_PLEXIGLASS	-115.1585413	-76.94647727	247.5	log_ForwardDetBank	matrixE12	dead	306
/musr/command	construct	box	GuideF07	10.4	218	2.5	G4_PLEXIGLASS	-127.9573153	-53.00165538	247.5	log_ForwardDetBank	matrixE11	dead	307
/musr/command	construct	box	GuideF08	10.4	218	2.5	G4_PLEXIGLASS	-135.8387613	-27.0200096	247.5	log_ForwardDetBank	matrixE10	dead	308
/musr/command	construct	box	GuideF09	10.4	218	2.5	G4_PLEXIGLASS	-138.5	-2.55E-14	247.5	log_ForwardDetBank	matrixE09	dead	309
/musr/command	construct	box	GuideF10	10.4	218	2.5	G4_PLEXIGLASS	-135.8387613	27.0200096	247.5	log_ForwardDetBank	matrixE08	dead	310
/musr/command	construct	box	GuideF11	10.4	218	2.5	G4_PLEXIGLASS	-127.9573153	53.00165538	247.5	log_ForwardDetBank	matrixE07	dead	311
/musr/command	construct	box	GuideF12	10.4	218	2.5	G4_PLEXIGLASS	-115.1585413	76.94647727	247.5	log_ForwardDetBank	matrixE06	dead	312
/musr/command	construct	box	GuideF13	10.4	218	2.5	G4_PLEXIGLASS	-97.93428919	97.93428919	247.5	log_ForwardDetBank	matrixE05	dead	313
/musr/command	construct	box	GuideF14	10.4	218	2.5	G4_PLEXIGLASS	-76.94647727	115.1585413	247.5	log_ForwardDetBank	matrixE04	dead	314
/musr/command	construct	box	GuideF15	10.4	218	2.5	G4_PLEXIGLASS	-53.00165538	127.9573153	247.5	log_ForwardDetBank	matrixE03	dead	315
/musr/command	construct	box	GuideF16	10.4	218	2.5	G4_PLEXIGLASS	-27.0200096	135.8387613	247.5	log_ForwardDetBank	matrixE02	dead	316

/musr/command construct polyconeA BackwardDetAssy 0 360 14 DetTankOuterZ DetTankOuterRi DetTankOuterRo G4_Al 0 0 79 log_SCMagnetBore norot dead 170
/musr/command construct polyconeA BackwardDetBank 0 360 10 DetTankInnerZ DetTankInnerRi DetTankInnerRo G4_AIR 0 0 0 log_BackwardDetAssy norot dead 171
# separate piece for the lining of the backward housing to distinguish from around scintillators (flypast muons may stop here). Sawn off at magnet end, continues in separate piece.
/musr/command construct tubs BackwardHousingBore 127 136 215 0 360 G4_Al 0 0 251 log_BackwardDetAssy norot dead 174
# --- SCINTILLATOR ---
/musr/command	construct	trd	ScintB64	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	0	-72	0	log_BackwardDetBank	matrixE01	musr/ScintSD	64
/musr/command	construct	trd	ScintB63	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	14.04650319	-70.61654019	0	log_BackwardDetBank	matrixE02	musr/ScintSD	63
/musr/command	construct	trd	ScintB62	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	27.55320713	-66.51932634	0	log_BackwardDetBank	matrixE03	musr/ScintSD	62
/musr/command	construct	trd	ScintB61	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	40.00105678	-59.86581209	0	log_BackwardDetBank	matrixE04	musr/ScintSD	61
/musr/command	construct	trd	ScintB60	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	50.91168825	-50.91168825	0	log_BackwardDetBank	matrixE05	musr/ScintSD	60
/musr/command	construct	trd	ScintB59	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	59.86581209	-40.00105678	0	log_BackwardDetBank	matrixE06	musr/ScintSD	59
/musr/command	construct	trd	ScintB58	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	66.51932634	-27.55320713	0	log_BackwardDetBank	matrixE07	musr/ScintSD	58
/musr/command	construct	trd	ScintB57	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	70.61654019	-14.04650319	0	log_BackwardDetBank	matrixE08	musr/ScintSD	57
/musr/command	construct	trd	ScintB56	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	72	-4.41053E-15	0	log_BackwardDetBank	matrixE09	musr/ScintSD	56
/musr/command	construct	trd	ScintB55	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	70.61654019	14.04650319	0	log_BackwardDetBank	matrixE10	musr/ScintSD	55
/musr/command	construct	trd	ScintB54	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	66.51932634	27.55320713	0	log_BackwardDetBank	matrixE11	musr/ScintSD	54
/musr/command	construct	trd	ScintB53	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	59.86581209	40.00105678	0	log_BackwardDetBank	matrixE12	musr/ScintSD	53
/musr/command	construct	trd	ScintB52	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	50.91168825	50.91168825	0	log_BackwardDetBank	matrixE13	musr/ScintSD	52
/musr/command	construct	trd	ScintB51	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	40.00105678	59.86581209	0	log_BackwardDetBank	matrixE14	musr/ScintSD	51
/musr/command	construct	trd	ScintB50	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	27.55320713	66.51932634	0	log_BackwardDetBank	matrixE15	musr/ScintSD	50
/musr/command	construct	trd	ScintB49	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	14.04650319	70.61654019	0	log_BackwardDetBank	matrixE16	musr/ScintSD	49
/musr/command	construct	trd	ScintB48	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	8.82107E-15	72	0	log_BackwardDetBank	matrixE17	musr/ScintSD	48
/musr/command	construct	trd	ScintB47	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-14.04650319	70.61654019	0	log_BackwardDetBank	matrixE18	musr/ScintSD	47
/musr/command	construct	trd	ScintB46	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-27.55320713	66.51932634	0	log_BackwardDetBank	matrixE19	musr/ScintSD	46
/musr/command	construct	trd	ScintB45	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-40.00105678	59.86581209	0	log_BackwardDetBank	matrixE20	musr/ScintSD	45
/musr/command	construct	trd	ScintB44	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-50.91168825	50.91168825	0	log_BackwardDetBank	matrixE21	musr/ScintSD	44
/musr/command	construct	trd	ScintB43	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-59.86581209	40.00105678	0	log_BackwardDetBank	matrixE22	musr/ScintSD	43
/musr/command	construct	trd	ScintB42	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-66.51932634	27.55320713	0	log_BackwardDetBank	matrixE23	musr/ScintSD	42
/musr/command	construct	trd	ScintB41	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-70.61654019	14.04650319	0	log_BackwardDetBank	matrixE24	musr/ScintSD	41
/musr/command	construct	trd	ScintB40	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-72	1.32316E-14	0	log_BackwardDetBank	matrixE25	musr/ScintSD	40
/musr/command	construct	trd	ScintB39	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-70.61654019	-14.04650319	0	log_BackwardDetBank	matrixE26	musr/ScintSD	39
/musr/command	construct	trd	ScintB38	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-66.51932634	-27.55320713	0	log_BackwardDetBank	matrixE27	musr/ScintSD	38
/musr/command	construct	trd	ScintB37	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-59.86581209	-40.00105678	0	log_BackwardDetBank	matrixE28	musr/ScintSD	37
/musr/command	construct	trd	ScintB36	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-50.91168825	-50.91168825	0	log_BackwardDetBank	matrixE29	musr/ScintSD	36
/musr/command	construct	trd	ScintB35	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-40.00105678	-59.86581209	0	log_BackwardDetBank	matrixE30	musr/ScintSD	35
/musr/command	construct	trd	ScintB34	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-27.55320713	-66.51932634	0	log_BackwardDetBank	matrixE31	musr/ScintSD	34
/musr/command	construct	trd	ScintB33	3.111636152	10.4	2.5	2.5	37	G4_PLASTIC_SC_VINYLTOLUENE	-14.04650319	-70.61654019	0	log_BackwardDetBank	matrixE32	musr/ScintSD	33
#
/musr/command	construct	tubs	CurveB48	27	32	10.4	90	90	G4_PLEXIGLASS	0	109	29.5	log_BackwardDetBank	matrixE09	dead	248
/musr/command	construct	tubs	CurveB49	27	32	10.4	90	90	G4_PLEXIGLASS	21.2648451	106.9055956	29.5	log_BackwardDetBank	matrixE08	dead	249
/musr/command	construct	tubs	CurveB50	27	32	10.4	90	90	G4_PLEXIGLASS	41.71249413	100.702869	29.5	log_BackwardDetBank	matrixE07	dead	250
/musr/command	construct	tubs	CurveB51	27	32	10.4	90	90	G4_PLEXIGLASS	60.5571554	90.63018774	29.5	log_BackwardDetBank	matrixE06	dead	251
/musr/command	construct	tubs	CurveB52	27	32	10.4	90	90	G4_PLEXIGLASS	77.07463915	77.07463915	29.5	log_BackwardDetBank	matrixE05	dead	252
/musr/command	construct	tubs	CurveB53	27	32	10.4	90	90	G4_PLEXIGLASS	90.63018774	60.5571554	29.5	log_BackwardDetBank	matrixE04	dead	253
/musr/command	construct	tubs	CurveB54	27	32	10.4	90	90	G4_PLEXIGLASS	100.702869	41.71249413	29.5	log_BackwardDetBank	matrixE03	dead	254
/musr/command	construct	tubs	CurveB55	27	32	10.4	90	90	G4_PLEXIGLASS	106.9055956	21.2648451	29.5	log_BackwardDetBank	matrixE02	dead	255
/musr/command	construct	tubs	CurveB56	27	32	10.4	90	90	G4_PLEXIGLASS	109	6.68E-15	29.5	log_BackwardDetBank	matrixE01	dead	256
/musr/command	construct	tubs	CurveB57	27	32	10.4	90	90	G4_PLEXIGLASS	106.9055956	-21.2648451	29.5	log_BackwardDetBank	matrixE32	dead	257
/musr/command	construct	tubs	CurveB58	27	32	10.4	90	90	G4_PLEXIGLASS	100.702869	-41.71249413	29.5	log_BackwardDetBank	matrixE31	dead	258
/musr/command	construct	tubs	CurveB59	27	32	10.4	90	90	G4_PLEXIGLASS	90.63018774	-60.5571554	29.5	log_BackwardDetBank	matrixE30	dead	259
/musr/command	construct	tubs	CurveB60	27	32	10.4	90	90	G4_PLEXIGLASS	77.07463915	-77.07463915	29.5	log_BackwardDetBank	matrixE29	dead	260
/musr/command	construct	tubs	CurveB61	27	32	10.4	90	90	G4_PLEXIGLASS	60.5571554	-90.63018774	29.5	log_BackwardDetBank	matrixE28	dead	261
/musr/command	construct	tubs	CurveB62	27	32	10.4	90	90	G4_PLEXIGLASS	41.71249413	-100.702869	29.5	log_BackwardDetBank	matrixE27	dead	262
/musr/command	construct	tubs	CurveB63	27	32	10.4	90	90	G4_PLEXIGLASS	21.2648451	-106.9055956	29.5	log_BackwardDetBank	matrixE26	dead	263
/musr/command	construct	tubs	CurveB64	27	32	10.4	90	90	G4_PLEXIGLASS	1.34E-14	-109	29.5	log_BackwardDetBank	matrixE25	dead	264
/musr/command	construct	tubs	CurveB33	27	32	10.4	90	90	G4_PLEXIGLASS	-21.2648451	-106.9055956	29.5	log_BackwardDetBank	matrixE24	dead	233
/musr/command	construct	tubs	CurveB34	27	32	10.4	90	90	G4_PLEXIGLASS	-41.71249413	-100.702869	29.5	log_BackwardDetBank	matrixE23	dead	234
/musr/command	construct	tubs	CurveB35	27	32	10.4	90	90	G4_PLEXIGLASS	-60.5571554	-90.63018774	29.5	log_BackwardDetBank	matrixE22	dead	235
/musr/command	construct	tubs	CurveB36	27	32	10.4	90	90	G4_PLEXIGLASS	-77.07463915	-77.07463915	29.5	log_BackwardDetBank	matrixE21	dead	236
/musr/command	construct	tubs	CurveB37	27	32	10.4	90	90	G4_PLEXIGLASS	-90.63018774	-60.5571554	29.5	log_BackwardDetBank	matrixE20	dead	237
/musr/command	construct	tubs	CurveB38	27	32	10.4	90	90	G4_PLEXIGLASS	-100.702869	-41.71249413	29.5	log_BackwardDetBank	matrixE19	dead	238
/musr/command	construct	tubs	CurveB39	27	32	10.4	90	90	G4_PLEXIGLASS	-106.9055956	-21.2648451	29.5	log_BackwardDetBank	matrixE18	dead	239
/musr/command	construct	tubs	CurveB40	27	32	10.4	90	90	G4_PLEXIGLASS	-109	-2.00E-14	29.5	log_BackwardDetBank	matrixE17	dead	240
/musr/command	construct	tubs	CurveB41	27	32	10.4	90	90	G4_PLEXIGLASS	-106.9055956	21.2648451	29.5	log_BackwardDetBank	matrixE16	dead	241
/musr/command	construct	tubs	CurveB42	27	32	10.4	90	90	G4_PLEXIGLASS	-100.702869	41.71249413	29.5	log_BackwardDetBank	matrixE15	dead	242
/musr/command	construct	tubs	CurveB43	27	32	10.4	90	90	G4_PLEXIGLASS	-90.63018774	60.5571554	29.5	log_BackwardDetBank	matrixE14	dead	243
/musr/command	construct	tubs	CurveB44	27	32	10.4	90	90	G4_PLEXIGLASS	-77.07463915	77.07463915	29.5	log_BackwardDetBank	matrixE13	dead	244
/musr/command	construct	tubs	CurveB45	27	32	10.4	90	90	G4_PLEXIGLASS	-60.5571554	90.63018774	29.5	log_BackwardDetBank	matrixE12	dead	245
/musr/command	construct	tubs	CurveB46	27	32	10.4	90	90	G4_PLEXIGLASS	-41.71249413	100.702869	29.5	log_BackwardDetBank	matrixE11	dead	246
/musr/command	construct	tubs	CurveB47	27	32	10.4	90	90	G4_PLEXIGLASS	-21.2648451	106.9055956	29.5	log_BackwardDetBank	matrixE10	dead	247
#
/musr/command	construct	box	GuideB48	10.4	218	2.5	G4_PLEXIGLASS	0	138.5	247.5	log_BackwardDetBank	matrixE01	dead	348
/musr/command	construct	box	GuideB49	10.4	218	2.5	G4_PLEXIGLASS	27.0200096	135.8387613	247.5	log_BackwardDetBank	matrixE32	dead	349
/musr/command	construct	box	GuideB50	10.4	218	2.5	G4_PLEXIGLASS	53.00165538	127.9573153	247.5	log_BackwardDetBank	matrixE31	dead	350
/musr/command	construct	box	GuideB51	10.4	218	2.5	G4_PLEXIGLASS	76.94647727	115.1585413	247.5	log_BackwardDetBank	matrixE30	dead	351
/musr/command	construct	box	GuideB52	10.4	218	2.5	G4_PLEXIGLASS	97.93428919	97.93428919	247.5	log_BackwardDetBank	matrixE29	dead	352
/musr/command	construct	box	GuideB53	10.4	218	2.5	G4_PLEXIGLASS	115.1585413	76.94647727	247.5	log_BackwardDetBank	matrixE28	dead	353
/musr/command	construct	box	GuideB54	10.4	218	2.5	G4_PLEXIGLASS	127.9573153	53.00165538	247.5	log_BackwardDetBank	matrixE27	dead	354
/musr/command	construct	box	GuideB55	10.4	218	2.5	G4_PLEXIGLASS	135.8387613	27.0200096	247.5	log_BackwardDetBank	matrixE26	dead	355
/musr/command	construct	box	GuideB56	10.4	218	2.5	G4_PLEXIGLASS	138.5	8.48E-15	247.5	log_BackwardDetBank	matrixE25	dead	356
/musr/command	construct	box	GuideB57	10.4	218	2.5	G4_PLEXIGLASS	135.8387613	-27.0200096	247.5	log_BackwardDetBank	matrixE24	dead	357
/musr/command	construct	box	GuideB58	10.4	218	2.5	G4_PLEXIGLASS	127.9573153	-53.00165538	247.5	log_BackwardDetBank	matrixE23	dead	358
/musr/command	construct	box	GuideB59	10.4	218	2.5	G4_PLEXIGLASS	115.1585413	-76.94647727	247.5	log_BackwardDetBank	matrixE22	dead	359
/musr/command	construct	box	GuideB60	10.4	218	2.5	G4_PLEXIGLASS	97.93428919	-97.93428919	247.5	log_BackwardDetBank	matrixE21	dead	360
/musr/command	construct	box	GuideB61	10.4	218	2.5	G4_PLEXIGLASS	76.94647727	-115.1585413	247.5	log_BackwardDetBank	matrixE20	dead	361
/musr/command	construct	box	GuideB62	10.4	218	2.5	G4_PLEXIGLASS	53.00165538	-127.9573153	247.5	log_BackwardDetBank	matrixE19	dead	362
/musr/command	construct	box	GuideB63	10.4	218	2.5	G4_PLEXIGLASS	27.0200096	-135.8387613	247.5	log_BackwardDetBank	matrixE18	dead	363
/musr/command	construct	box	GuideB64	10.4	218	2.5	G4_PLEXIGLASS	1.70E-14	-138.5	247.5	log_BackwardDetBank	matrixE17	dead	364
/musr/command	construct	box	GuideB33	10.4	218	2.5	G4_PLEXIGLASS	-27.0200096	-135.8387613	247.5	log_BackwardDetBank	matrixE16	dead	333
/musr/command	construct	box	GuideB34	10.4	218	2.5	G4_PLEXIGLASS	-53.00165538	-127.9573153	247.5	log_BackwardDetBank	matrixE15	dead	334
/musr/command	construct	box	GuideB35	10.4	218	2.5	G4_PLEXIGLASS	-76.94647727	-115.1585413	247.5	log_BackwardDetBank	matrixE14	dead	335
/musr/command	construct	box	GuideB36	10.4	218	2.5	G4_PLEXIGLASS	-97.93428919	-97.93428919	247.5	log_BackwardDetBank	matrixE13	dead	336
/musr/command	construct	box	GuideB37	10.4	218	2.5	G4_PLEXIGLASS	-115.1585413	-76.94647727	247.5	log_BackwardDetBank	matrixE12	dead	337
/musr/command	construct	box	GuideB38	10.4	218	2.5	G4_PLEXIGLASS	-127.9573153	-53.00165538	247.5	log_BackwardDetBank	matrixE11	dead	338
/musr/command	construct	box	GuideB39	10.4	218	2.5	G4_PLEXIGLASS	-135.8387613	-27.0200096	247.5	log_BackwardDetBank	matrixE10	dead	339
/musr/command	construct	box	GuideB40	10.4	218	2.5	G4_PLEXIGLASS	-138.5	-2.55E-14	247.5	log_BackwardDetBank	matrixE09	dead	340
/musr/command	construct	box	GuideB41	10.4	218	2.5	G4_PLEXIGLASS	-135.8387613	27.0200096	247.5	log_BackwardDetBank	matrixE08	dead	341
/musr/command	construct	box	GuideB42	10.4	218	2.5	G4_PLEXIGLASS	-127.9573153	53.00165538	247.5	log_BackwardDetBank	matrixE07	dead	342
/musr/command	construct	box	GuideB43	10.4	218	2.5	G4_PLEXIGLASS	-115.1585413	76.94647727	247.5	log_BackwardDetBank	matrixE06	dead	343
/musr/command	construct	box	GuideB44	10.4	218	2.5	G4_PLEXIGLASS	-97.93428919	97.93428919	247.5	log_BackwardDetBank	matrixE05	dead	344
/musr/command	construct	box	GuideB45	10.4	218	2.5	G4_PLEXIGLASS	-76.94647727	115.1585413	247.5	log_BackwardDetBank	matrixE04	dead	345
/musr/command	construct	box	GuideB46	10.4	218	2.5	G4_PLEXIGLASS	-53.00165538	127.9573153	247.5	log_BackwardDetBank	matrixE03	dead	346
/musr/command	construct	box	GuideB47	10.4	218	2.5	G4_PLEXIGLASS	-27.0200096	135.8387613	247.5	log_BackwardDetBank	matrixE02	dead	347
#
# backward det tank continuation beyond magnet. Ends at 666 (det) or 745 world
# option on pumped or at atm here too
/musr/command construct tubs BackwardDetExtn 127 136 98.5 0 360 G4_Al 0 0 643.5 log_World norot dead 190
/musr/command construct tubs BackwardDetExtnFill 0 127 98.5 0 360 G4_Galactic 0 0 643.5 log_World norot dead -5
/musr/command construct tubs BackwardDetFlange 136 235 10 0 360 G4_Al 0 0 735 log_World norot dead 191
/musr/command construct tubs BackwardDetFlangeFill 0 136 1.5 0 360 G4_Galactic 0 0 743.5 log_World norot dead -6
# Hall probe carrier plates, 620mm in from ends = 125 at outer face. 46 in Det coords
/musr/command arrayDef HallCarrierZ  6 -32 -26 -26 -8  -8   0
/musr/command arrayDef HallCarrierRi 6  36  36  81 81  81  81
/musr/command arrayDef HallCarrierRo 6  86  86  86 86 126 126
/musr/command construct polyconeA ForwardHall  0 360 6 HallCarrierZ HallCarrierRi HallCarrierRo G4_Al 0 0 -125 log_SCMagnetBore matrix180y dead 155
/musr/command construct polyconeA BackwardHall 0 360 6 HallCarrierZ HallCarrierRi HallCarrierRo G4_Al 0 0  125 log_SCMagnetBore norot      dead 175
# "instrumentation flange" with Hall probe and vacuum ports, world z=745 to 945
/musr/command construct tubs InstFlangePipe 165 178 100 0 360 G4_Al 0 0 845 log_World norot dead 192
/musr/command construct tubs InstFlangeF1 178 212 10 0 360 G4_Al 0 0 755 log_World norot dead 193
/musr/command construct tubs InstFlangeF2 178 325 10 0 360 G4_Al 0 0 935 log_World norot dead 194
/musr/command construct tubs InstFlangeFill 0 165 100 0 360 G4_Galactic 0 0 845 log_World norot dead -7
# Flypast tank z=945 to 1825 inclusive (guess: drawings not available). Pipe 945-1790 Flange/end 1790-1825
/musr/command construct tubs FlypastTank 265 275 422.5 0 360 G4_Al 0 0 1367.5 log_World norot dead 195
/musr/command construct tubs FlypastTankFill 0 265 422.5 0 360 G4_Galactic 0 0 1367.5 log_World norot dead -8
/musr/command construct tubs FlypastTankEndPlate 0 275 17.5 0 360 G4_Al 0 0 1807.5 log_World norot dead 199
#
##---------------------------------------------------------
#/musr/command logicalVolumeToBeReweighted mu log_pbCollimator_1  6
#/musr/command logicalVolumeToBeReweighted mu log_pbCollimator_2  5
#/musr/command logicalVolumeToBeReweighted mu log_activeCollim    4
##---------------------------------------------------------
/musr/command visattributes log_World visible
/musr/command visattributes log_SCMagnetBody red
/musr/command visattributes log_ForwardDetBank green
/musr/command visattributes log_BackwardDetBank green
/musr/command visattributes ForwardDetBank green
#/musr/command visattributes SquareSamplePlate visible
#/musr/command visattributes beampipeshell visible
#/musr/command visattributes beampipeflange visible
#/musr/command visattributes beampipewindow visible
#/musr/command visattributes M0 visible
#/musr/command visattributes GPDmHolder visible
/musr/command visattributes log_BeamPipeWindow invisible
/musr/command visattributes log_target invisible
/musr/command visattributes log_BackwardHousingBore invisible
#/musr/command visattributes log_ScintB38 green
#/musr/command visattributes log_CurveB38 green
#/musr/command visattributes log_GuideB38 green
#/musr/command visattributes G4_PLASTIC_SC_VINYLTOLUENE red
#/musr/command visattributes G4_Pb invisible
/musr/command visattributes log_CCRHotFlange RA_style
/musr/command visattributes log_CCRHotDisc RA_style
/musr/command visattributes log_CCRColdDisc RA_style
/musr/command visattributes log_CCRColdRod RA_style
/musr/command visattributes G4_He red
#
####################################################################################
#########################  M A G N E T I C     F I E L D  #########################
###################################################################################
# Set magnetic field  (set field intensity in T and sigma in mm)
# syntax for magneticfield:  fromfile filename fieldValue
#                            uniform  fieldValue         
#                            gaussian fieldValue sigma
#                            
# for HiFi, offset the field to Z=-300mm so the "anchor" point is in the beam pipe
# allows arbitrary stuff to be at global (0,0,0)
# field scan...
#/musr/command globalfield centralSolenoidField 0. 0. -300. fromfile 2D HiFi_2D_map_offsetZ.table log_FieldOrigin 0.0 2.0 21
# or one fixed field...
/musr/command globalfield centralSolenoidField 0. 0. -300. fromfile 2D HiFi_2D_map_offsetZ.table log_FieldOrigin 5.0
# or transverse field (approximate length, centred in bore)
#/musr/command globalfield TransverseXSaddle 150. 150. 200. uniform 0 0 0 log_SCMagnetBore 0.01 0.0 0.0  0 0 0
# small steps to get spirals

####################################################################################
#########################  ELECTRIC    F I E L D  #########################
###################################################################################

#/musr/command globalfield electric_field 0. 0. -300. uniform 0. 0. 500. log_World 0. 0. 0. 0. 0. 1.0

/musr/command globalfield setparameter SetLargestAcceptableStep 10
/musr/command globalfield setparameter SetMinimumEpsilonStep 5e-5
/musr/command globalfield setparameter SetMaximumEpsilonStep 0.001
/musr/command globalfield setparameter SetDeltaOneStep 0.1
/musr/command globalfield setparameter SetDeltaIntersection 0.01
/musr/command globalfield printparameters
/musr/command globalfield printFieldValueAtPoint 0 50 -600
/musr/command globalfield printFieldValueAtPoint 0 50 -500
/musr/command globalfield printFieldValueAtPoint 0 50 -400
/musr/command globalfield printFieldValueAtPoint 0 50 -300
/musr/command globalfield printFieldValueAtPoint 0 50 -200
/musr/command globalfield printFieldValueAtPoint 0 50 -100
/musr/command globalfield printFieldValueAtPoint 0 50 0
/musr/command globalfield printFieldValueAtPoint 0 50 100
/musr/command globalfield printFieldValueAtPoint 0 50 200
/musr/command globalfield printFieldValueAtPoint 0 50 300

###################################################################################
#########################  P H Y S I C S      P R O C E S S E S  ##################
###################################################################################
# Geant 4.9.4
/musr/command process addDiscreteProcess gamma G4PhotoElectricEffect
/musr/command process addDiscreteProcess gamma G4ComptonScattering
/musr/command process addDiscreteProcess gamma G4GammaConversion
/musr/command process addDiscreteProcess gamma G4RayleighScattering
/musr/command process addProcess         e-    G4eMultipleScattering    -1  1  1
/musr/command process addProcess         e-    G4eIonisation            -1  2  2
/musr/command process addProcess         e-    G4eBremsstrahlung        -1  3  3
/musr/command process addProcess         e+    G4eMultipleScattering    -1  1  1
/musr/command process addProcess         e+    G4eIonisation            -1  2  2
/musr/command process addProcess         e+    G4eBremsstrahlung        -1  3  3
/musr/command process addProcess         e+    G4eplusAnnihilation       0 -1  4
/musr/command process addProcess         mu-   G4MuMultipleScattering   -1  1  1
/musr/command process addProcess         mu-   G4MuIonisation           -1  2  2
/musr/command process addProcess         mu-   G4MuBremsstrahlung       -1  3  3
/musr/command process addProcess         mu-   G4MuPairProduction       -1  4  4
/musr/command process addProcess         mu+   G4MuMultipleScattering   -1  1  1
/musr/command process addProcess         mu+   G4MuIonisation           -1  2  2
/musr/command process addProcess         mu+   G4MuBremsstrahlung       -1  3  3
/musr/command process addProcess         mu+   G4MuPairProduction       -1  4  4
#
#/home/install/geant4.9.3/source/processes/electromagnetic/utils/src/G4EnergyLossMessenger.cc
######## /process/msc/StepLimit Minimal | UseDistanceToBoundary | UseSafety 
/process/msc/StepLimit UseSafety
#/process/msc/LateralDisplacement
/process/msc/RangeFactor 0.04
/process/msc/GeomFactor 2.5
#/process/msc/FactorForAngleLimit
/process/msc/Skin 3.0
#/process/msc/ThetaLimit 0.2 rad
###################################################################################
##################  S O M E   O T H E R    P A R A M E T E R S   ##################
###################################################################################
# Store all events into the ROOT tree or just the interesting ones ? (true is default)
/musr/command storeOnlyEventsWithHits false
# Set the minimum time separation between two subsequent signals in the same detector (in ns)
/musr/command signalSeparationTime 10
#
/musr/run/howOftenToPrintEvent 1000
/musr/command maximumRunTimeAllowed 220000
/musr/run/randomOption 1
#/musr/command killAllNeutrinos false
###################################################################################
#########################   R O O T     O U T P U T  ##############################
###################################################################################
/musr/command rootOutput det_VvvKine       off
/musr/command rootOutput det_VvvX          off
/musr/command rootOutput det_VvvY          off
/musr/command rootOutput det_VvvZ          off
/musr/command rootOutput det_VvvVolID      off
/musr/command rootOutput det_VvvProcID     off
/musr/command rootOutput det_VvvTrackID    off
/musr/command rootOutput det_VvvParticleID off
/musr/command rootOutput nOptPhot          off
/musr/command rootOutput odet_ID           off
/musr/command rootOutput odet_nPhot        off
/musr/command rootOutput odet_timeFirst    off
/musr/command rootOutput odet_timeA        off
/musr/command rootOutput odet_timeB        off
/musr/command rootOutput odet_timeC        off
/musr/command rootOutput odet_timeD        off
/musr/command rootOutput odet_timeE        off
/musr/command rootOutput odet_timeLast     off
###################################################################################
#########################  V I S U A L I S A T I O N ##############################
###################################################################################
/vis/disable

#/control/execute vis.mac

#/control/execute visDawn201.mac
#/control/execute visVRML.mac
###################################################################################
######################### P A R T I C L E   G U N #################################
###################################################################################
#
# steering effects of:
# EMU (4.5kG):   y=3.2 mm, a=-1.13 deg, Y0=3.2-1200*tan(-1.13deg)=26.8697
# MUSR (L, 3kG): y=1.83, a=-0.066,  Y0=3.2123
# MUSR (T, 3kG): y=0.31, a=+0.165,  Y0=-3.1458
# then:
# /gun/vertex 0 Y0 -1200 mm
# /gun/tilt 0 a 0

#
/gun/vertex 0 0 -1200 mm
/gun/vertexsigma 25 50 0 mm
/gun/primaryparticle mu+
#---/gun/vertexboundary: rMaxAllowed, zMinAllowed, zMaxAllowed
/gun/vertexboundary 120 -1300 -1100 mm
/gun/momentum 28.63 MeV
# sigma = 3%  ==> sigma 27*0.03 = 0.81
# special for high freq precession, need monochromatic beam
/gun/momentumsmearing 0.66 MeV
#---/gun/momentumboundary: pMinAllowed, pMaxAllowed, dummy
#/gun/momentumboundary 20 40 0 MeV
#---/gun/tilt: xangle, yangle, dummy
/gun/tilt 0  0.0 0.00 deg
#---/gun/tiltsigma: xangleSigma, yangleSigma, dummy  (1 degree on 1 meter ~ 17mm)
/gun/tiltsigma 0.4 0.4 0 deg
# focal length 1200mm so 1mm off = tan-1(1/1200) = 0.04775
/gun/pitch 0.04775 deg
/gun/muonPolarizVector 0 0 1
/gun/starttimesigma 35 ns
#---/gun/decaytimelimits:  decayMin, decayMax, decayTime
/gun/decaytimelimits -1 -1 2197.03 ns
###################################################################################
########################  B E A M    O N  #########################################
###################################################################################
#/run/beamOn 8000000
/run/beamOn 100000
#/run/beamOn 10

```

</details>



<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/231299e0-7ce0-43eb-8e26-26b5932f780c" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/8a469a97-7eb5-4954-ba19-7eb6df58b803" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/daea8a0c-d915-419e-8ddf-195264ac9c5f" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/601a1559-1c7c-4371-b27e-d0d83a8c876f" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/06bfb7ba-c2d1-4860-921c-a8060b84466a" />



## 650 and 700 microns mylar degrader comparisons to g4beamline with muCool physics 

### 650 microns mylar and 100 microns of aluminium 

<details>


<summary>input.g4bl</summary>


```

physics muCool list=0 

trackcuts keep=mu+ maxTime=1e+9 steppingVerbose=1

param epsMax=1e-3

**********************************Parameters******************************************

************************************Gas cell*******************************************
* cell dimensions in mm defined, and He-4 gas parameters defined

# how far from the start of the world the gas cell will begin
param cell_start=10.0

# length and radius dimensions
param -unset cell_length=300.0
param -unset cell_radius=40.0

# Gas constant cm3*atm/K/mol
param R=82.056

# mass and temperature of He-4
param MHe=4.002602
param He_temp=290

# mbar, converted to atm 
param -unset Pressure=1000/1013 
param He_density=($Pressure*$MHe)/($R*$He_temp)

*****************************Fields*************************************************

# magnetic fields
param sol_inner_R=$cell_radius+0.1 
param sol_outer_R=$sol_inner_R+2

****************************Placing the gas cell*************************************

# define He-4 gas at some density and temperature
material He Z=2 A=$MHe state=g density=$He_density temperature=$He_temp pressure=$Pressure

# creating the gas cell and placing the cell
tubs gas_cell outerRadius=$cell_radius length=$cell_length material=He color=0,1,0
place gas_cell z=$cell_start+($cell_length*0.5)


*******************************Degrader parameters**************************************
* degrader thickness in mm

# in mm
param -unset mylar_thickness=0.7

# in K
param degrader_temp=298

# defining the degrader and placing the degrader
tubs mylar outerRadius=$cell_radius length=$mylar_thickness material=MYLAR color=1,0,0 
place mylar z=0.9*$cell_start

param -unset al_thickness=0.1

# defining the degrader and placing the degrader
tubs aluminium outerRadius=$cell_radius length=$al_thickness material=Al color=1,0,0 
place aluminium z=0.8*$cell_start

*****************************Fields****************************************************

************************Electric field*************************************************

*****************************Magnetic field********************************************

# defines the solenoidal field parameters, small offset used so that particle trakcs that 
# die on the solenoid are not included in the beamlossntuple

coil default material=Cu 

solenoid default alternate=1 color=0,1,0 kill=1

coil Focus1 innerRadius=$sol_inner_R outerRadius=$sol_outer_R length=$cell_length*2

# need a coil and current, coil defined above as Focus1
solenoid USFocus coilName=Focus1 current=1990 

# field lines shown in visualisation
fieldlines exit=1 center=0,0,$cell_start nLines=100

# adds the solenoid to the world
place USFocus z=($cell_length/2)+$cell_start


********************************Setting up the beam************************************

# mean momentum value chosen for Gaussian beam
param Ek=4 M=105.658
param P=sqrt(($M+$Ek)*($M+$Ek)-$M*$M)

beam gaussian beamZ=-$cell_start sigmaX=5 sigmaY=5 meanMomentum=$P sigmaP=0.02*$P nEvents=10000 particle=mu+

************************Setting up the tuples*****************************************

fieldntuple field file=field z=-10,1010,10 format=ascii

**************************zntuple*****************************************************

zntuple zloop=-$cell_start:($cell_start+$cell_length):10 format=asciiExtended

***********************beamlossntuple trace profile***********************************

beamlossntuple $He_density filename=beamloss require=(z>$cell_start&&z<$cell_start+$cell_length&&(Pz*Pz+Py*Py+Px*Px)<0.0001&&PDGid==-13&&(x*x+y*y<$cell_radius*$cell_radius)) format=asciiExtended

profile filename=profile.txt particle=mu+ zloop=-$cell_start:($cell_start+$cell_length):10 coordinates=centerline

*****************************timentuples***********************************************

do tim 0 1000
  timentuple time_output file=time_output time=$tim format=asciiExtended referenceParticle=1
enddo 

```


</details>

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/0a99f678-fec8-4af8-9541-ca1c23c0ddda" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/dcd75ba9-edf3-40f0-909a-4bf687290716" />

### After 300 mm of 1 bar 290 K helium 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/18e7d8e8-9718-4e08-928a-2c27e2008f05" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/b76f1527-0e40-4cd6-ad60-081dd4134bfd" />

* From the TRIM and g4beamline simulations can see that more muons are being stopped in the musrSim calculation than is for the others 
* Need to see if there is a missing physics list in the musrSim or if it is simulating the interactions in the helium wrong because it doesn't have the low energy processes that are simulated in the others 
* Want to check if it is because the aluminium is too thin that the simulation isn't picking it up 


## Tests 

* Try increasing the thickness of the aluminium to 120 microns and 200 microns 

### 120 microns aluminium 

* 6027.mac file 

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/614c0ad5-0b7a-481e-a3ee-066dec45cebf" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/e2e4bf96-0e02-431b-93af-0ca63c995417" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/21444f6b-2cb1-48ee-8a97-fca636984f76" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/de0c0a25-6cdd-439f-8fd2-140582d4f0f8" />

### Stopping in the sample

* First shows the distribution from musrSim 
* Second shows the stopping distribution from muCool g4beamline, data taken from beamlossntuple with the restrictions shown below 
* Can see that the amplitude from g4beamline is higher than the stopping distribution from musrSim, both were simulated using 100,000 muons 

```
beamlossntuple beamloss filename=beamloss require=(z>$cell_start&&z<$cell_start+$cell_length&&(Pz*Pz+Py*Py+Px*Px)<0.0001&&PDGid==-13&&(x*x+y*y<$cell_radius*$cell_radius)) format=asciiExtended
```
<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/0132cb65-f6f8-497f-8783-b4a924739f8d" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/6344f83e-42a2-4bfc-84e9-4134901f21b2" />

### After degraders trim vs g4beamline 

* TRIM was run using trim.dat file so that it wasn't a pencil beam going through the degraders for both 
* TRIM was still run with 10,000 because of the limit of how many you can have a trim.dat file, because you can have up to 9999 entries 
* G4beamline run has a small bunch still at 4 MeV because of the muons that didn't go through the degrader because of the small radius of the cell

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/4d24d647-2d03-493e-a082-591a296d1cf5" />
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/5163b422-6b9e-4c0c-ae75-34005682a3e3" />

### 200 microns aluminium 

* 60128.mac file 

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/34347f87-4033-4081-b8c6-6f1b80a835de" />
<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/b1a5e5bf-6ad1-44ee-a680-9d3eeeeebd0f" />
<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/1eb9565f-408c-4dc3-a346-66f833be5619" />
<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/21c3e464-af12-48d8-9e61-83f87961fb4d" />


### Stopping the helium 

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/d21f4b46-69a4-4bf2-8f78-144a9f601f07" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/aa1f2963-e4f0-4edd-bcc6-859b086233ce" />


### After the degrader g4beamline versus TRIM 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/b181e158-d3db-461c-b074-041a39b9c03e" />

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/c968a147-8ee6-4d9b-9159-871490b2cecb" />


### Electrode at the end 

* Realised don't have a matching electrode after the end of the cell 
* Kept the parameters the same as 60128 run 

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/fb697796-d76b-4b8a-9b84-9d49853d479e" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/106287ac-c178-407a-82ae-e6765c1aebfa" />

<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/bb07a12f-c00b-49c9-b422-fcd3825bc488" />
<img width="373" height="223" alt="image" src="https://github.com/user-attachments/assets/b20ea09d-a6b5-4f4a-b38d-5c3d4f3b415c" />

## In g4beamline 

* 700 microns of mylar 
* 100 microns of aluminium 
* 1 bar 290 K helium 

* Below shows the stopping distribution with and without an e-field applied to the system 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/ee7bc7a3-c4a0-4b47-a7fc-d2e3908dddf0" />


### No e-field 

![energy_v_time_log](https://github.com/user-attachments/assets/914574f4-25c1-45ed-8893-65349813f0fd)

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/8bc8f967-58f1-44e5-b5ae-1400e333662b" />



### With an e-field 

* First tried an e-field of 0.816 MV/m because it was higher than we could apply practically but would help kick slower muons to see if could do it 

<img width="
373" height="263" alt="image" src="https://github.com/user-attachments/assets/004943bb-929f-40bd-88e6-418fe5eec295" />
![energy_v_time_log](https://github.com/user-attachments/assets/22e0acd4-8939-42cd-acad-f08f0fec1715)

![graph](https://github.com/user-attachments/assets/d89466d8-4a13-499c-889a-404f0452bd55)


## Using TRIM transmit file 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/b140a865-8897-430d-a49a-2a2891f344f7" />

### With an e-field 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/4fd1c7d7-2ae0-4be5-82a4-ff36e16ed6b2" />

![energy_v_time_log](https://github.com/user-attachments/assets/ab651bc1-b549-4983-9d19-b7fae41dfdf5)

### 150 mbar instead of 1 bar 

* Wanted to see how relevant the helium pressure was to the number of muons that were entering the frictional cooling regime and so re-ran the simulation with 150 mbar 290 K helium 
* Changed the E-field to aim for similar equilibrium energy at this lower density - 0.19 MV/m 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/92ed4ddb-abde-4208-93e8-23a3d56e0c22" />


![graph](https://github.com/user-attachments/assets/24d62496-d009-4f25-864c-5ef5e3359682)
![energy_v_time_log](https://github.com/user-attachments/assets/bc7090a3-9e57-4130-aa8f-c2f7d982bd79)



