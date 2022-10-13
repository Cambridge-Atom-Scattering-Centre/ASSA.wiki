Welcome to the ASSA wiki!

Atom Surface Scattering Analysis package primarily provides functions and methods for analysing He-3 Spin-Echo data.

## List of files

### Classes

### Functions

#### Beam parameters

The function `beamprops` defines parameters for the He-3 beam according to one of the follow:
 - the temperature of the gas behind the nozzle (`'temp'`), 
 - the energy of the beam (`'energy'`),
 - or the magnitude of the wavevector of the beam (`'wavevector'`).
All three values are returned by the function.

```MATLAB
param = 'temp';
value = 37.5; % K
mass = 3; % amu
[ki, Ei, T] = beamprops(param, value, mass)
```

#### Convert from energy to wavector

The function `de2dk` converts a change in energy for a, specified incident energy, incident angle, and total scattering angle into a parallel momentum transfer.

`E0` - incident energy (meV)  
`dE` - energy change (meV)  
`theta_i` - incident angle (degrees)  
`theta_tot` - total scattering angle (degrees)  

```MATLAB
dk = de2dk(E0, dE, theta_i, theta_tot);
```

### Scripts

#### Physical constants

The file `load_chess_parameters.m` loads physical constants for the SpinEcho into the current workspace, e.g. Boltzman constant, all of which are prefixed `SE_`.