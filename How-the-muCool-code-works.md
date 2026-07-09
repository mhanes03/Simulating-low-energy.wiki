## How the muCool code works 

A pdf with further details can be found [here](https://github.com/mhanes03/Simulating-low-energy/blob/main/how_mucool_code_works.pdf), chapters two and three of [13] were used to create these summaries. 

## Physics processes in the code 

Above 1 keV the muCool physics list uses the standard Geant4 processes that are shown below, these processes are aimed for muons at MeV and GeV energies. Below 1 keV the low energy processes will turn on. These are low energy elastic collisions and charge exchange processes (the formation and ionisation of muonium). These processes are only relevant for low energy positive muons in helium gas. 

<img width="613" height="447" alt="image" src="https://github.com/user-attachments/assets/be32c063-79f7-40db-95c8-ccbee1693af4" />

## Comparisons to SRIM/TRIM

### Standard Geant4 

The stopping curve shown below compares the standard Geant4 processes with SRIM and from the comparison can see that the curve do not match below 1 keV. This is because the Geant4 assumes the stopping power is directly proportional to the muon velocity below 1 keV, but this is not an accurate assumption due to the threshold effect. Can see that above 1 keV Geant4 and SRIM do match this is because they use the same velocity scaled proton data up until 200 keV, where Geant4 starts to use theoretical Bethe-Bloch formula with a small correction for a smooth correction above 100 keV which is were the deviation comes from. 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/5261eeff-f14c-4ac8-af7f-7f46466bd064" />

### Before fudge factor 

The plot shown below shows how the stopping curve changes when these new low energy processes were added, these match better below 100 eV which only the shape of the nuclear contributions being different. This comes from SRIM using an interatomic potential and Geant4 uses Born-Oppenheimer approximation. The discrepancy below 1 keV for the elastic collisions is due to the missing process of muonium excitation. 
 
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/3707cfe8-1709-4daf-9c79-6a1bebe98694" />

### Modified Geant4

In standard Geant4 the elastic collisions of muons in helium, and the charge exchange processes of muons are not modelled therefore the cross section data of protons in helium are scaled appropriately. The elastic cross section data was energy scaled and the inelastic cross sections were velocity scaled. Once the muonium excitation was approximated the stopping curves much better as shown below. 

<img width="373" height="263" alt="cross_section_data_scaled" src="https://github.com/user-attachments/assets/e84cff9a-caa2-40c4-9a4b-d8eb6b8d3782" />
<img width="373" height="263" alt="SRIM_modified_g4_stp" src="https://github.com/user-attachments/assets/ffea1533-fe48-481c-8bd6-6f91ad0fd966" />

## What muCool code does underneath

Above 1 keV the physics list uses standard Geant4 processes and below 1 keV it switches to using the low energy collision and effective charge processes. The processes are carried out in steps, where one of the competing processes are chosen and carried out. The collisions are done one at a time and between collisions the muon, muonium, propagate freely. 

$\lambda_{i}\left(E_{\mu}\right) = \frac{1}{N\sigma_{i}\left(E_{\mu}\right)}$

$P_{i}\left(l_{i}\right) = 1 - e^{-\frac{l_{i}}{\lambda_{i}}}$

$n_{\lambda,i} = \Sigma_{j}\frac{\Delta l_{j}}{\lambda_{i,j}}$ 

$P_{i} = 1 - e^{-n_{\lambda,i}}$

### If an elastic collision is chosen 

$E_{\mu} = E_{\mu} - dT$

$dT = \frac{2m_{\mu}m_{He}}{\left(m_{\mu} + m_{He}\right)^{2}}\left(1 - cos\theta\right)E_{\mu}$

$tan\theta = \frac{sin\chi}{cos\chi + \frac{m_{\mu}}{m_{He}}}$

### If an inelastic collision is chosen 

  $Q_{loss} = 13.6 \  eV + \Delta Q$


   $Q_{capture} = 11 \ eV + \Delta Q$



   $`\Delta Q = \begin{cases}
        220 \ MeV \ cm^{2}/g \cdot \rho \cdot l \cdot \frac{E_{\mu} - 300 \ eV }{700 eV } & \text{for} \  E_{\mu} > 300 \ eV \\
        0  & \text{for} \ E_{\mu} < 300 \ eV 
    \end{cases}`$




## Limitations of the code 

* Inelastic processes such as muonium excitation are not implemented properly and instead an additional energy loss is added between 300 eV and 1 keV. This did not affect the muCool simulations because the muons did not spend a long time in this energy range. This is added as shown in the equations below. 
 

  $Q_{loss} = 13.6 \  eV + \Delta Q$


   $Q_{capture} = 11 \ eV + \Delta Q$



   $`\Delta Q = \begin{cases}
        220 \ MeV \ cm^{2}/g \cdot \rho \cdot l \cdot \frac{E_{\mu} - 300 \ eV }{700 eV } & \text{for} \  E_{\mu} > 300 \ eV \\
        0  & \text{for} \ E_{\mu} < 300 \ eV 
    \end{cases}`$

* Other processes not implemented properly are helium excitation and ionisation which are a very small contribution to the stopping power 
* Muonium elastic scattering of muonium and helium was predicted to have the same cross section as muons and helium because there are no theoretical predictions for muonium 
