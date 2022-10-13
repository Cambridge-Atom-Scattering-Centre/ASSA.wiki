
### Beam parameters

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

### Convert from energy to wavector

The function `de2dk` converts a change in energy for a, specified incident energy, incident angle, and total scattering angle into a parallel momentum transfer.

`E0` - incident energy (meV)  
`dE` - energy change (meV)  
`theta_i` - incident angle (degrees)  
`theta_tot` - total scattering angle (degrees)  

```MATLAB
dk = de2dk(E0, dE, theta_i, theta_tot);
```

### Calculate delta K off specular

`dK_for_gammaOfSpec_Ei` calculates the parallel momentum transfer for a specified distance (angle) from specular.

`Ei` - incident energy (meV)
`gammaOffSpec` - distance from specular (degrees)
`tot_angle` - [optiona] total scattering angle (degrees)

```MATLAB
% Specifying total scattering angle
dK = dK_for_gammaOfSpec_Ei(Ei, gammaOffSpec, tot_angle)

% Default total scattering angle (44.4deg)
dK = dK_for_gammaOfSpec_Ei(Ei, gammaOffSpec)
```