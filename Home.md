Welcome to the ASSA wiki!

Atom Surface Scattering Analysis package primarily provides functions and methods for analysing He-3 Spin-Echo data.

## List of files

### Classes

### Functions

#### Beam parameters

The function `beamprops` defines parameters for the He-3 beam according to one of:
 - the temperature of the gas behind the nozzle,
 - the energy of the beam,
 - or the magnitude of the wavevector of the beam.
All three values are returned by the function.

```MATLAB
[ki, Ei, T] = beamprops(param, value, mass)
```

### Scripts

#### Physical constants

The file `load_chess_parameters.m` loads physical constants for the SpinEcho into the current workspace, e.g. Boltzman constant, all of which are prefixed `SE_`.