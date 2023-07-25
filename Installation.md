The installation of the suite itself simply requires cloning the present git repository:
```
git clone https://github.com/s-ilic/ECLAIR.git
```
The resulting folder should contain:
  * a `likelihoods` folder containing a number of sub-folders, each corresponding to a single dataset/likelihood in the form of a Python module;
  * an `inputs` folder containing
    * a detailed `template.ini` configuration file with many comments,
    * a `params_reference.ini` configuration file containings parameter presets for many models and likelihoods,
    * a simple example file `example_short.ini` (see Usage section);
  * an empty `outputs` folder;
  * `ECLAIR_mcmc.py`, the main script for running Monte Carlo Markov chains;
  * `ECLAIR_maximize.py`, a script for running a search for a global likelihood maximum;
  * `ECLAIR_plots.py`, a script for analyzing and plotting the content of the ECLAIR output files;
  * `ECLAIR_parser.py`, a parser module for `.ini` files, used by the three aforementioned scripts.