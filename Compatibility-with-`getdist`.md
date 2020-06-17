The following option:
```
  -og, --output-getdist
                        Outputs a getdist-formatted version of the chains with
                        same root file names.
```
creates three files (`.txt`, `.ranges` and `.paramnames`) in a format that is compatible with the popular `getdist` python package. Note that all the analysis settings -- including --- are applied to chain before the getdist-compatible files as resulting chain file 