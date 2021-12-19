## Main code

The ECLAIR suite is written in Python and thus requires a working Python 2 or 3 installation. Installation the suite simply requires cloning the present git repository:
```
git clone https://github.com/s-ilic/ECLAIR.git
```
It also requires a small number of additional Python modules, namely `numpy` (for general-purpose array manipulation), `scipy` (for some specific calculations), `matplotlib` (for the plotting scripts), and `emcee` (for MCMC sampling). All those packages can be installed with a simple `pip` ([the Python package installer](https://pip.pypa.io/en/stable/)) command:
```
pip install numpy matplotlib emcee --user
```

Optionally, ECLAIR also requires the `h5py` module if you wish to use the HDF5 binary data file format for MCMC outputs, although plain text outputs are also available. To install it, use:
```
pip install h5py --user
```

Finally, if you wish to parallelize ECLAIR runs via MPI, you also need to install the `schwimmbad` module with: 
```
pip install schwimmbad --user
```

## CLASS Boltzmann code

Currently, the Boltzman code CLASS is the only "theoretical engine" interfaced to ECLAIR. As such, its installation is required to run the ECLAIR suite, and especially the installation of its associated CLASS Python wrapper `classy`. Please refer to the CLASS code [webpage](http://class-code.net) and [GitHub repository](https://github.com/lesgourg/class_public) for detailed installation instructions, altough the following lines should work for most users:
```
git clone https://github.com/lesgourg/class_public.git
cd class_public
make
```

Note that users are not limited to using the "vanilla" version of CLASS: **ECLAIR is compatible with any variant or modification based on CLASS**, as long as the name of the corresponding Python wrapper is correctly passed to the `which_class` option in the ECLAIR `.ini` file.

## Likelihood-related prerequisites

### Planck likelihoods

The ECLAIR suite comes bundled with a Planck 2015 and 2018 CMB likelihoods modules. However, their usage requires first the installation of the latest official Planck likelihood code ([direct download link](http://pla.esac.esa.int/pla/aio/product-action?COSMOLOGY.FILE_ID=COM_Likelihood_Code-v3.0_R3.01.tar.gz)). Please refer to the Readme file enclosed within it for detailed installation instructions. **After a successful installation, the associated Python wrapper should be callable by your Python installation**, i.e. the following command:
```
python -c "import clik"
```
should not yield any error.

Secondly, using those likelihoods also requires downloading the corresponding baseline 2015 ([direct link](http://pla.esac.esa.int/pla/aio/product-action?COSMOLOGY.FILE_ID=COM_Likelihood_Data-baseline_R2.00.tar.gz)) or/and 2018 ([direct link](http://pla.esac.esa.int/pla/aio/product-action?COSMOLOGY.FILE_ID=COM_Likelihood_Data-baseline_R3.00.tar.gz)) Planck CMB data release, all available at the [Planck legacy archive](http://pla.esac.esa.int/pla/#cosmology). You will also need to create two environment variables (adding them e.g. to your `.bashrc` file) named `PLANCK_2015_DATA` or/and `PLANCK_2018_DATA`, pointing respectively to the 2015 and 2018 release data folders (which contain the `low_l`, `hi_l`, etc, subfolders).

### ACTPol likelihood

The use of the ACTPol lite DR4 (from Aiola et al. 2020 and Choi et al. 2020) requires the installation of the dedicated python likelihood package `pyactlike`, which also contains the ACTPol data files. This can be done via the following set of commands, to be typed in a terminal anywhere on your machine:
```
git clone https://github.com/ACTCollaboration/pyactlike
cd pyactlike
pip install . --user
cd ..
rm -rf pyactlike
```

### Keck array/BICEP2 likelihood

Using the Keck array/BICEP likelihoods requires the additional installation of the `pandas` python package, which can be done by typing in a terminal:
```
pip install pandas --user
```
While the Keck array/BICEP likelihood codes are included in the ECLAIR repository, the associated data files are not present on the ECLAIR github repository due to their relatively large size. In order to use those likelihoods, the data files need to be downloaded separately and placed in the corresponding ECLAIR likelihood folder. This can be done via the following set of commands, to be typed in the main ECLAIR folder:

#### For BK15
```
wget http://bicepkeck.org/BK15_datarelease/BK15_cosmomc.tgz
tar -xf BK15_cosmomc.tgz
cp -r BK15_cosmomc/data/BK15 likelihoods/BK15/data
rm -rf BK15_cosmomc BK15_cosmomc.tgz
```
#### For BK18
```
wget http://bicepkeck.org/BK18_datarelease/BK18_cosmomc.tgz
tar -xf BK18_cosmomc.tgz
cp -r BK18_cosmomc/data/BK18lf_dust likelihoods/BK18/data
rm -rf BK18_cosmomc BK18_cosmomc.tgz
```

### SPT3G likelihood

While the SPT3G likelihood code (from Dutcher et al. 2021) is included in the ECLAIR repository, the associated data files are not present on the ECLAIR github repository due to their relatively large size. In order to use those likelihoods, the data files need to be downloaded separately and placed in the corresponding ECLAIR likelihood folder. This can be done via the following set of commands, to be typed in the main ECLAIR folder:
```
wget https://pole.uchicago.edu/public/data/dutcher21/SPT3G_2018_EETE_likelihood.tar.gz
tar -xf SPT3G_2018_EETE_likelihood.tar.gz
mv SPT3G_2018_EETE_likelihood/data/SPT3G_Y1_EETE likelihoods/SPT3G_2020/data
rm -rf SPT3G_2018_EETE_likelihood SPT3G_2018_EETE_likelihood.tar.gz 
```

### JLA likelihood

While the JLA likelihood code (from Betoule et al. 2014) is included in the ECLAIR repository, the associated data files are not present on the ECLAIR github repository due to their relatively large size. In order to use this likelihood, those data files need to be downloaded separately and placed in the corresponding ECLAIR likelihood folder. The JLA likelihood also requires the installation of the `numexpr` Python package for speeding up heavy matrix calculations. All of this can be done via the following set of commands, to be typed in the main ECLAIR folder:
```
wget http://supernovae.in2p3.fr/sdss_snls_jla/jla_likelihood_v6.tgz
tar -xf jla_likelihood_v6.tgz
cp jla_likelihood_v6/data/jla_*_covmatrix.dat likelihoods/JLA/.
cp jla_likelihood_v6/data/jla_lcparams.txt likelihoods/JLA/.
rm -rf jla_likelihood_v6 jla_likelihood_v6.tgz
pip install numexpr --user
```

### Pantheon likelihood

While the Pantheon likelihood code (from Scolnic et al. 2018) is included in the ECLAIR repository, the associated data files are not present on the ECLAIR github repository due to their relatively large size. In order to use this likelihood, those data files need to be downloaded separately and placed in the corresponding ECLAIR likelihood folder. This can be done via the following set of commands, to be typed in the main ECLAIR folder:
```
wget https://raw.githubusercontent.com/dscolnic/Pantheon/master/lcparam_full_long.txt -O likelihoods/Pantheon/lcparam_full_long.txt
wget https://raw.githubusercontent.com/dscolnic/Pantheon/master/sys_full_long.txt -O likelihoods/Pantheon/sys_full_long.txt
sed -i -e 's/biascor//g' likelihoods/Pantheon/lcparam_full_long.txt
```
Note that the last line aims at correcting a slight mistake in the main Pantheon data file (removes one too many column titles).