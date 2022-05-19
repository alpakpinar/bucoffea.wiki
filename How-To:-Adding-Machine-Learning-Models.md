This framework currently supports the integration of neural network models, saved as Keras outputs. Such models are dynamically loaded into runtime using `tensorflow-cpu` package, and can be ran together with the analysis to evaluate scores on inputs. This section has the details on how to integrate a Keras-output model to `bucoffea` and run it on the intended analysis input.

## Specifying ML models

The paths to the saved neural network models are stored in `models` directory. During analysis execution (e.g. VBF H(inv) processor), a model with a specified path can be loaded in runtime, and score predictions from this model can be obtained and saved as a histogram. In the VBF H(inv) processor, this is implemented [here](https://github.com/alpakpinar/bucoffea/blob/master_UL/bucoffea/vbfhinv/vbfhinvProcessor.py#L591-L596).

In order to specify a certain model, two things need to be done:
- The model directory (output of Keras' `save_model`) should be placed under the `bucoffea/models` directory. 
- This model path must then be specified in the `vbfhinv.yaml` configuration file, [here](https://github.com/alpakpinar/bucoffea/blob/master_UL/bucoffea/config/vbfhinv.yaml#L139-L141). 

Below, we have a working example of a Convolutional Neural Network (CNN) model, used in the VBF H(inv) processor. The path of the model to load is read, and model is loaded within the VBF H(inv) processor as follows:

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
