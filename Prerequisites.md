### Main code

The ECLAIR suite is written in Python and thus requires a working Python 2 or 3 installation. It also requires a small number of additional Python modules, namely `numpy` (for general-purpose array manipulation), `matplotlib` (for the plotting scripts), and `emcee` (for sampling). All those packages can be installed with a simple `pip` ([the Python package installer](https://pip.pypa.io/en/stable/)) command:
```
pip install numpy matplotlib emcee
```

Optionally, ECLAIR also requires the `h5py` module if you wish to use the HDF5 binary data file format for MCMC outputs, although plain text outputs are also available. To install it, use:
```
pip install h5py
```

Finally, if you wish to parallelize ECLAIR runs via MPI, you also need to install the `schwimmbad` module with: ```
pip install schwimmbad
```

### CLASS


### Planck likelihoods
