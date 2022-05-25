**Note:** This documentation is under progress and will be improved soon.

To visualize how the observed data and background predictions look like in an analysis region (possibly together with signal), stack plots are often very useful. These plots will show how much contribution is coming from each background source, and how the overall background prediction compares with data, within statistical uncertainties.

## Stack Plots for VBF H(inv)

The functionality to produce stack plots are located under `plot/studies/stack_plot` directory. For VBF H(inv) analysis use cases, stack plots can be created using the `plot_data_mc.py` script, located [here](https://github.com/alpakpinar/bucoffea/blob/master_UL/bucoffea/plot/studies/stack_plot/plot_data_mc.py). This script takes a couple command line arguments, which can be found by executing `./plot_data_mc.py --help`. More details will be included below.

## Procedure

### Producing HF Noise Estimate
For the stack plot script to work, we first need to produce an additional `.root` file, which specifies the template for the forward-jet (HF) noise estimation we have for the signal region. This is done via the `get_hf_noise_estimate.py` script, located in the same directory [here](https://github.com/alpakpinar/bucoffea/blob/master_UL/bucoffea/plot/studies/stack_plot/get_hf_noise_estimate.py). To see a full list of command line options, please execute `./get_hf_noise_estimate.py --help`.

Given the merged accumulator input, this script can be run as follows:

```bash
./get_hf_noise_estimate.py /path/to/input/merged/acc
```

By default, this script will produce HF noise estimates for both 2017 and 2018, and all distributions specified in the `distributions.py` script. We can customize these options as follows:

```bash
# Run only on 2017, only for distributions matching "ak4_.*"
./get_hf_noise_estimate.py /path/to/input/merged/acc --years 2017 --distribution 'ak4_.*'

# Or just produce the noise estimate as a function of the CNN score
./get_hf_noise_estimate.py /path/to/input/merged/acc --distribution 'cnn_score'
```
