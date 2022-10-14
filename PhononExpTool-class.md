This class contains a series of methods for analysing phonon data. The class does not define objects with certain properties, it is just used to group functions together.

## `calcMeasurementsParams`

Calculates the Spin-Echo experiments needed to map out a specific phonon mode.

Inputs:  
`E0` - the mean incident beam energy (meV)  
`FWHM` - full width at half maximum of the spread in energies of the incident beam (meV)  
`max_dEexchange` - the maximum energy exchange with the surface we wish to probe (meV)  
`theta_i` - incident angle (degrees)  
`theta_tot` - total scattering angle (degrees)  
`PhononModel` - ????  

Outputs:  
`lambda_i_Mat` - ????  
`lambda_f_Mat` - ????  
`wavelengthIntMat` - ????  
`tilt` - ???? 

Outputs:  


```MATLAB
[lambda_i_Mat, lambda_f_Mat, wavelengthIntMat, tilt] = ...
    calcMeasurementsParams(E0, FWHM, max_dEexchange, theta_i, theta_tot, PhononModel)
```

## `projectByTilt`

## `OneD2finalLambda`

## `wavelength2energy`

## `calcMinWithForModeInTilt`

## `exploreMeasurements`