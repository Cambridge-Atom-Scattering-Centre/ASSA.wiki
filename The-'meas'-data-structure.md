Data taken at CASC is recorded in a Matlab 'struct' (structure array) in a Matlab binary data files (`.mat`). Note that `.mat` files can be read by other software, e.g. [scipy with python](https://docs.scipy.org/doc/scipy/reference/generated/scipy.io.loadmat.html).

The struct inside the data file is always labelled `meas` (short for measurement). The contents of the `meas` struct varies depending on the type of measurement being taken.

## 'Dynamics' measurements

'Dynamics' measurements record an ISF (intermediate scattering function) for a particular Delta K and are stored in files with the prefix `dy`.

`spec` -   
`psu` -  
`ibase` -  
`tilt` -  
`numloops` -  
`count_time` -  
`beam` -  
`phasecoil` -  
`sepoint` -  
`dK` -  
`loop` -  
`mean` -  
`all` -  
`endBkg` -  
`endStatus -  