# Configuration files

The construction goal for this framework is to separate as far as possible the analysis logic from any specific parameter values. The `dynaconf` package is used to provide configurations that can easily be loaded, edited, split by data taking conditions, etc. 

Configuration parameters are stored in a single config file like [`monojet.yaml`](https://github.com/bu-cms/bucoffea/blob/master/bucoffea/config/monojet.yaml). The file has a `default` section, where general parameters can be configured for all years (e.g. if the same jet pt cut is applied for all years you want to look at). To accommodate year-dependent choices (e.g. b tag working points, trigger choices,  etc), there are additional configuration sections `era2016`, `era2017`, etc, which overwrite the parameter values in the `default` section. Each of the sections defines an environment. When the each processor is given input data, it should decide which environment to use based on the input dataset. The logic is pretty simple: If the dataset is from 2016, use 2016 settings. If it's from 2017, use 2017 settings. And so forth. This is implemented e.g. [here](https://github.com/bu-cms/bucoffea/blob/1734f64423cfb47478e8b24d1f435ba7f26574c6/bucoffea/monojet/monojetProcessor.py#L108-L120).


### Parameter access

It's easiest to understand how to use the configuration from a simple example. Let's say our configuration file has this part in it:

```yaml
era2016:
  selection:
    signal:
      recoil: 250    # min
```

The logic here is that all cuts for event selection go under the "selection" header. Cuts for the signal selection go under "signal", and the cut on the recoil variable is 250 GeV. We could also specify minimal and maximal cuts with a further nested layer, but this suffices for now.

To read this configuration in python, we do something along the lines of:

```python
print(cfg.SELECTION.SIGNAL.RECOIL)
# --> 250
```

The parameters are trivially accessed by using the configuration dictionary keys as attributed to the configuration object. They are given in all caps in order to visually separate them from "normal" python code.

### Specifying ML models

The paths to the saved neural network models are stored in `models` directory. During analysis execution (e.g. VBF H(inv) processor), a model with a specified path can be loaded in runtime, and score predictions from this model can be obtained and saved as a histogram. In the VBF H(inv) processor, this is implemented [here](https://github.com/alpakpinar/bucoffea/blob/master_UL/bucoffea/vbfhinv/vbfhinvProcessor.py#L591-L596).

In order to specify a certain model, two things need to be done:
- The model directory (output of Keras' `save_model`) should be placed under the `bucoffea/models` directory. 
- This model path must then be specified in the `vbfhinv.yaml` configuration file, [here](https://github.com/alpakpinar/bucoffea/blob/master_UL/bucoffea/config/vbfhinv.yaml#L139-L141). 

The path of the model to load is read, and model is loaded within the VBF H(inv) processor as follows:

```python
# Load the model, notice how the directory path is read dynamically
# from the configuration file
model_dir = bucoffea_path(cfg.NN_MODELS.CONVNET.PATH)
model = load_model(model_dir)

# Normalize the images + put them in a stack with the proper shape        
jetimages_norm = prepare_data_for_cnn(jet_images)

# Obtain predictions from the model
df['nn_score'] = model.predict(jetimages_norm)
```

The score distribution is then saved as a histogram, which is done [here](https://github.com/alpakpinar/bucoffea/blob/master_UL/bucoffea/vbfhinv/vbfhinvProcessor.py#L957-L958). 
