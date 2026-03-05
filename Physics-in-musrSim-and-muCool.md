## musrSim 

```c++

#include "G4MuonDecayChannel.hh"
#include "G4DecayTable.hh"
//cks Added to have Geant default muon decay with spin
#include "G4MuonDecayChannelWithSpin.hh"
#include "G4MuonRadiativeDecayChannelWithSpin.hh"
#include "G4RadioactiveDecay.hh"
#include "G4IonConstructor.hh"
//TS Classes which account for Muonium as "particle" and its spin
#include "musrMuonium.hh"
#include "MuDecayChannel.hh"
#include "MuDecayChannelWithSpin.hh"
//
#include "G4OpAbsorption.hh"
#include "G4OpRayleigh.hh"
#include "G4OpBoundaryProcess.hh"
#include "G4OpWLS.hh"
#include "G4OpticalPhysics.hh"

```


```c++

#include "G4ComptonScattering.hh"
#include "G4GammaConversion.hh"
#include "G4PhotoElectricEffect.hh"
#include "G4RayleighScattering.hh"

// #include "G4MultipleScattering.hh"   // obsolete in Geant4.9.4

#include "G4eMultipleScattering.hh"
#include "G4eIonisation.hh"
#include "G4eBremsstrahlung.hh"
#include "G4eplusAnnihilation.hh"

#include "G4MuMultipleScattering.hh"
#include "G4MuIonisation.hh"
#include "G4MuBremsstrahlung.hh"
#include "G4MuPairProduction.hh"

#include "G4hMultipleScattering.hh"
#include "G4hIonisation.hh"

#include "G4UserSpecialCuts.hh"

```


```c++

// For Coulomb scattering instead of multiple scattering
#include "G4CoulombScattering.hh"
//cks 14.12.2011  #include "G4CoulombScatteringModel.hh"

// For Muonium formation in the Carbon foil
#include "musrMuFormation.hh" // includes the yield function Y = Y(E).

// For muon energy loss in thin Carbon foil
#include "musrMuEnergyLossLandau.hh"

// For a simple Muonium "scattering" when Mu hits solid materials
#include "musrMuScatter.hh"

// For optical photons
#include "G4Scintillation.hh"
#include "G4Cerenkov.hh"

// For models
#include "G4ProcessTable.hh"
#include "G4WentzelVIModel.hh"
//#include "G4UrbanMscModel90.hh"
//cks 14.12.2011  #include "G4UrbanMscModel92.hh"
//#include "G4UrbanMscModel93.hh"
#include "G4UrbanMscModel.hh"

```

## Energy loss of charged particles

https://geant4.web.cern.ch/documentation/dev/prm_html/PhysicsReferenceManual/electromagnetic/energy_loss/enloss.html 

### G4MuIonisation 

* This is contained in musrSim and contains Bethe-Bloch model for ionisation, as well as the Bragg Model 
* Bragg model is valid for protons with kinetic energy less than 0.2 MeV 
* Bethe Bloch is valid for protons with kinetic energy between 0.2 MeV and 1 GeV, there is an extra list of G4MuBetheBloch for above 1 GeV protons 