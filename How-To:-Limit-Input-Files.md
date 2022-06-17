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

A few output files will be created by the `limit.py` script, under the `output` directory. 

The most important file is the limit input ROOT file itself, which is named as `legacy_limit_vbf.root`. This file will contain sub-directories, `category_vbf_2017` and `category_vbf_2018`, which includes histograms for years `2017` and `2018` respectively. Note that if you only run one of the years (e.g. `--years 2017`), only that category will be present in the file.

We can explore the file as follows:
```bash
root -l legacy_limit_vbf.root

root [1] .ls
TFile**		legacy_limit_vbf.root	
 TFile*		legacy_limit_vbf.root	
  KEY: TDirectoryFile	category_vbf_2017;1	category_vbf_2017

root [2] category_vbf_2017->cd()
(bool) true
```
 
In addition to the ROOT file, there will be to text files saved, which contain information about the state of the repository when the command is executed. `INFO.txt` file will store the git hash commit, and the command line arguments given to the `limit.py` script. `dataset_mapping_2017.txt` (and/or `2018`) will store the mappings of dataset names to histogram names in the output ROOT file, so that the user can verify which dataset was used as input for a given histogram.

A sample output from `dataset_mapping_2017.txt` can be looking like this (only dimuon region shown here):

```
Region: cr_2m_vbf

Dataset name                                     Histogram name
-----------------------------------------------  ----------------
DYJetsToLL_Pt_FXFX_2017                          Zmm_qcdzll
EWKW2Jets_WToLNu_M-50-mg_2017                    Zmm_ewkwjets
EWKZ2Jets_ZToLL_M-50_withDipoleRecoil-mg_2017    Zmm_ewkzll
EWKZ2Jets_ZToNuNu_M-50_withDipoleRecoil-mg_2017  Zmm_ewkzjets
MET_2017                                         Zmm_data
WJetsToLNu_Pt-FXFX_2017                          Zmm_qcdwjets
```

And that's it! Now you are ready to copy the limit input ROOT file to the fit framework, and start fitting.

**Note:** If you want to scale the MC in specific regions, this is also supported by `limit.py` script. See the sub-section below for how to do that.

### Scaling the MC for the ROOT files

`limit.py` script has an optional `--mcscales` command line argument, that will take a CSV file which has the scales we want to apply per analysis region. If such a file is specified, `limit.py` will scale the MC histograms in the specified regions before saving it to the ROOT file. The CSV file must have the following format:

```
# Region,scale
sr_vbf_no_veto_all,0.65 
cr_1m_vbf,0.65 
cr_2m_vbf,0.65 
```

Once the CSV file is there, you can provide it with `--mcscales` argument to the `limit.py` script:

```bash
./limit.py /path/to/merged/acc/output --channel vbf --years 2017 --mcscales scales.txt
```
