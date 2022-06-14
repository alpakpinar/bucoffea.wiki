Using the output of analysis processors, ROOT files can be created that will be inputs to the fit later on. These files typically have a histogram for each process and region considered in the analysis. These can also be referred to as "pre-fit" expectation values of the physics processes. Below, the workflow to produce these files are described.

### Creating Limit Input Files

The source code responsible to create these ROOT files live under `limit` directory, located [here](https://github.com/alpakpinar/bucoffea/tree/master_UL/bucoffea/limit). One can use the `limit.py` script to generate output ROOT files to be used in the fit. This script **must** always be pointed to the directory which has the merged coffea files (i.e. output of `bumerge`). This script also takes a number of other command line arguments, some of which can be summarized as follows:

- `--distribution`: The distribution to save in the ROOT files. Default is `cnn_score`, corresponding to the convolutional neural network (CNN) score. Supported values are: `cnn_score`, `dnn_score`, `mjj`.
- `--channel`: Comma separated values representing channels to make the files for, default is `vbfhinv`.
- `--years`: The data taking years to save under the limit input files. Default is both `2017` and `2018`.
- `--unblind`: Flag telling `limit.py` to save the observed data in the signal region. If this is not the case, a dummy data (QCD Zvv) will be saved for signal region observed data.
- `--one-fifth-unblind`: Apply a scaling of 0.2 to signal region MC. Provide this option **only if** a one fifth unblinding is done on the actual observed data.

As an example, to create the limit input files for VBF H(inv) analysis, this script can be executed as follows:

```bash
./limit.py /path/to/merged/acc/output --channel vbf
```

If we want to instead make the file only for 2017, and do a 1/5th unblinding, we could instead do:
```bash
./limit.py /path/to/merged/acc/output --channel vbf --years 2017 --one-fifth-unblind
```

### Output Files

To be continued here...

