**Note:** This documentation is under progress and will be improved soon.

To visualize how the observed data and background predictions look like in an analysis region (possibly together with signal), stack plots are often very useful. These plots will show how much contribution is coming from each background source, and how the overall background prediction compares with data, within statistical uncertainties.

## Stack Plots for VBF H(inv)

For VBF H(inv) analysis use cases, stack plots can be created using the `plot_data_mc.py` script, located [here](https://github.com/alpakpinar/bucoffea/blob/master_UL/bucoffea/plot/studies/15Apr21_ReReco_UL/plot_data_mc.py). This script takes a couple command line arguments, which can be found by executing `./plot_data_mc.py --help`. More details will be included below.

### Procedure

For the stack plot script to work, we first need to produce an additional `.root` file, which specifies the template for the forward-jet (HF) noise estimation we have for the signal region. **Will continue here with the final recipe...**