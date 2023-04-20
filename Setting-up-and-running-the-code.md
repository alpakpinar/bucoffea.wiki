# Setup

## Python virtual environments
It is generally a good idea to work in a python virtual environment. The virtual environment provides a completely separate python environment to you in which you can easily install all the packages you need and are at the same time separated from other packages installed on your machine. This way, it is easy to exactly define the environment and prevent misconfiguration.

Instructions for how to setup a virtual environment are all over the internet, one example is [here](https://hepdata-lib.readthedocs.io/en/latest/setup.html#sec-setup-virtualenv). 

## Setup on LXPlus

If you want to run at LXPlus infrastructure, use these instructions to create and activate a working environment:
```
# Create a Python3 virtual environment for this project
source /cvmfs/sft.cern.ch/lcg/views/LCG_95apython3/x86_64-centos7-gcc8-opt/setup.sh
ENVNAME="bucoffeaenv"
python -m venv ${ENVNAME}

# Activate it, type "deactivate" anytime to exit
source ${ENVNAME}/bin/activate

# Add the libraries within this environment to Python search path
export PYTHONPATH=${PWD}/${ENVNAME}/lib/python3.6/site-packages:$PYTHONPATH
```

It is useful to save this script into a "env.sh" to conveniently set up the environment every time:
```
source /cvmfs/sft.cern.ch/lcg/views/LCG_95apython3/x86_64-centos7-gcc8-opt/setup.sh
ENVNAME="bucoffeaenv"
source ${ENVNAME}/bin/activate
export PYTHONPATH=${PWD}/${ENVNAME}/lib/python3.6/site-packages:$PYTHONPATH
```

### Package installation
This package is installable via pip. For most purposes, you will want to check out a local copy of the repository and then install from that copy after activating your virtual environment.

```
# Check out the main working branch: master_UL
git clone --branch master_UL git@github.com:alpakpinar/bucoffea.git

# Update the pip version (necessary for tensorflow-cpu requirement)
python -m pip install --upgrade pip

# Install the package
python -m pip install -e bucoffea
pip install matplotlib==3.2.1
pip install mplhep==0.1.14

# Update the PyYAML version to >= 6.0
pip install --upgrade PyYAML

cd bucoffea
```

## Running the analysis

### Just over a few files

Check out the `./scripts/run_quick.py` script to see how to quickly run over a few handpicked files, which may be useful for testing. `run_quick.py` script takes a single argument, a flag specifying which processor to run on. To run the VBF H(inv) processor, specify `vbfhinv` as follows:

```bash
./scripts/run_quick.py vbfhinv
```

The output will be saved in a file named `vbfhinv_${dataset}.coffea` depending on the name of the dataset you ran over.

#### Using large data sets

Currently, HTCondor submission is used to run over large numbers of input files. The submission is implemented in the `execute/buexec` script. Please note that **a valid VOMS proxy is required** for `buexec` command to work, if you don't have one yet, please follow the steps [here](https://twiki.cern.ch/twiki/bin/view/CMSPublic/WorkBookStartingGrid#ObtainingCert) to get a VOMS certificate, and install it on the lxplus machine. 

To get the idea, you run a test job to process some of the SingleMuon data:

```bash
# Submits a job to HTCondor, executing VBF H(inv) processor (as "vbfhinv" is specified)
buexec -j1 vbfhinv submit --dataset 'SingleMuon_2017B' --asynchronous --eventsperjob 5000000 --name "test_submission"

# --dataset argument can also be a regular expression specifying multiple datasets
buexec -j1 vbfhinv submit --dataset 'MET.*2017.*' --asynchronous --eventsperjob 5000000 --name "test_submission"
```

This will submit an HTCondor job running on 1 CPU per node (`-j`), to run over pre-processed data from the EOS area. Files related to job submission, as well as the job output can be found in the `submission/test_submission/` directory. Check it out!

If you are running a larger number of jobs, it's easy to loose track of them. The `bumon` tool will allow you to track all jobs belonging to a given submission. Usage is easy:

`bumon submission/test_submission/`

**Note:** Currently on LXplus, there is an issue with `bumon` such that the job updates do not appear. If this is the case for you, you can use `condor_q` to manually check the job status instead.
