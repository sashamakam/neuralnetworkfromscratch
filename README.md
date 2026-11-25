# Neural Network from Scratch

A NumPy implementation of a two-layer neural network, explored on tabular Bengaluru housing data. The notebook implements weight initialization, ReLU and sigmoid activations, forward propagation, backpropagation, and gradient descent.

## Run the experiment

From the repository root, create and activate a Python virtual environment, then run:

```sh
python -m pip install jupyter numpy pandas matplotlib seaborn scikit-learn
jupyter notebook neuralnetwork.ipynb
```

The main notebook reads [cleandata.csv](cleandata.csv) and explores scikit-learn tree baselines on the preprocessed target. The network is a learning experiment with near-chance training accuracy in the saved run.

The [EDA notebook](eda%20for%20housingdataset.ipynb) explores the raw dataset. To rerun it here, update the first CSV path to `Bengaluru_House_Data copy.csv`.
