# Autograd

![Python](https://img.shields.io/badge/language-Python-blue.svg) ![Repo Size](https://img.shields.io/github/repo-size/PawanKiitb/mini-gpt) ![Last Commit](https://img.shields.io/github/last-commit/PawanKiitb/mini-gpt)

A custom autograd engine, implememnted from scratch by constructing a small wrapper around NumPy arrays. It provides a robust way of calculating of gradients for deep learning models.

## Directory Structure

```
autograd/
├── Tensor.py
├── requirements.txt
├── .gitignore
├── nn/   
│   ├── activations.py     
│   ├── loss.py       
│   ├── nn.py         
│   └── optimizers.py          
├──  utils/           
|   ├── helper.py
|   └── visualization.py
└── examples/
    ├── demo1.ipynb
    ├── demo2.ipynb
    └── demo3.ipynb
```

## Features

- **Operations** Supports around 20 operations over tensors, numpy arrays, float and int data types
- **Loss Function** Supports Cross-Entropy Loss, Mean Squared Error Loss and Negative Log Likelihood Loss function.
- **Layers** Provides 6 layer types, including regularization methods like LayerNorm and DropOut and allows easy implementation of new layers for activations functions
- **Optimizers** Supports 4 optimizer types from SGD to Adam. Also provides StepLR.

## Usage

Example usage has been given in exampes folder, with three demos.
