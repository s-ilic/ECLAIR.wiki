## Main code

The ECLAIR suite is written in Python and thus requires a working Python 3 installation. Installing the suite simply requires to clone the present git repository:
```
git clone https://github.com/s-ilic/ECLAIR.git
```
The code also requires a small number of additional Python modules, namely:
- `numpy` (for general-purpose array manipulation)
- `scipy` (for some specific calculations)
- `matplotlib` (for the plotting scripts)
- `getdist` (for converting ECLAIR chains to the getdist format)
- `emcee` and/or `zeus` (for MCMC sampling)

All those packages can be installed with a simple `pip` ([the Python package installer](https://pip.pypa.io/en/stable/)) command:
```
pip install numpy scipy matplotlib getdist emcee zeus-mcmc
```

Optionally, if you wish to **parallelize ECLAIR runs via MPI**, you also need to install the `mpi4py` and `schwimmbad` modules, which can be done with: 
```
pip install mpi4py schwimmbad
```

## CLASS Boltzmann code

Currently, the Boltzman code CLASS is the only "theoretical engine" interfaced to ECLAIR. As such, its installation is required to run the ECLAIR suite, and especially the installation of its associated CLASS Python wrapper `classy`. Please refer to the CLASS code [webpage](http://class-code.net) and [GitHub repository](https://github.com/lesgourg/class_public) for detailed installation instructions, although the following lines should work for most users:
```
git clone https://github.com/lesgourg/class_public.git
cd class_public
make
```

Note that **ECLAIR is compatible with any variant or modified version of CLASS**, as long as the name of the corresponding Python wrapper is correctly passed to the `which_class` option in the ECLAIR `.ini` file (you can modify the name of the CLASS Python wrapper by editing its setup.py file before compiling).

## Likelihood-related prerequisites

### 1) Background measurements

#### "BG.SN.JLA"

*Python modules*:
- `numexpr`, can be installed via `pip install numexpr`

*Datasets*:
```
# Commands to be typed in the main ECLAIR folder:
wget http://supernovae.in2p3.fr/sdss_snls_jla/jla_likelihood_v6.tgz   # download compressed dataset
tar -xf jla_likelihood_v6.tgz                                         # untar archive
cp jla_likelihood_v6/data/jla_*_covmatrix.dat likelihoods/JLA/.       # copy relevant files to ECLAIR likelihood folder
cp jla_likelihood_v6/data/jla_lcparams.txt likelihoods/JLA/.
rm -rf jla_likelihood_v6 jla_likelihood_v6.tgz                        # cleanup
```

#### "BG.SN.Pantheon"

*Datasets*:
```
# Commands to be typed in the main ECLAIR folder:
wget https://raw.githubusercontent.com/dscolnic/Pantheon/master/lcparam_full_long.txt -O likelihoods/Pantheon/lcparam_full_long.txt
wget https://raw.githubusercontent.com/dscolnic/Pantheon/master/sys_full_long.txt -O likelihoods/Pantheon/sys_full_long.txt
sed -i -e 's/biascor//g' likelihoods/Pantheon/lcparam_full_long.txt
# Note that the last line aims at correcting a slight mistake in the main Pantheon data file (removes one unnecessary column titles).
```

### 2) Cosmic microwave background measurements

#### "BG.CMB.Planck.PR2" and "BG.CMB.Planck.PR3" 

*Python modules*:

Requires the installation of the latest official Planck likelihood code ([direct download link](http://pla.esac.esa.int/pla/aio/product-action?COSMOLOGY.FILE_ID=COM_Likelihood_Code-v3.0_R3.10.tar.gz)). Please refer to the Readme file enclosed within that archive for detailed instructions. After a successful installation, the command `python -c "import clik"` should not yield any error.

*Datasets*:

Requires downloading the PR2 ([direct link](http://pla.esac.esa.int/pla/aio/product-action?COSMOLOGY.FILE_ID=COM_Likelihood_Data-baseline_R2.00.tar.gz)) or/and PR3 ([direct link](http://pla.esac.esa.int/pla/aio/product-action?COSMOLOGY.FILE_ID=COM_Likelihood_Data-baseline_R3.00.tar.gz)) Planck datasets, all available at the [Planck legacy archive](http://pla.esac.esa.int/pla/#cosmology). **You will also need to create two environment variables** (adding them e.g. to your `.bashrc` file) named `PLANCK_PR2_DATA` or/and `PLANCK_PR3_DATA`, pointing respectively to the PR2 and PR3 data folders (which contain the `low_l`, `hi_l`, etc, subfolders).

#### ACTPol likelihood

The use of the ACTPol lite DR4 (from Aiola et al. 2020 and Choi et al. 2020) requires the installation of the dedicated python likelihood package `pyactlike`, which also contains the ACTPol data files. This can be done via the following set of commands, to be typed in a terminal anywhere on your machine:
```
git clone https://github.com/ACTCollaboration/pyactlike.git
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

