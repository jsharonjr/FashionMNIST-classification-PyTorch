# Fashion-MNIST Project (Using PyTorch)

This project classifies the **Fashion-MNIST** dataset using a convolutional neural network built with PyTorch.
It includes dataset preparation, a custom CNN with batch normalization, training, validation, and performance visualization.

## Project Overview

Fashion-MNIST is a benchmark image classification dataset containing grayscale clothing images across 10 categories.
In this notebook, the images are resized, converted to tensors, and fed into a CNN for training and evaluation.

## Dataset

The dataset used in this project is Fashion-MNIST from Zalando Research. 
The notebook uses:
- `FashionMNIST` training set.
- `FashionMNIST` validation/test set.   

Images are resized to `16 x 16` and converted to tensors before being passed to the network.

## Model Architecture

The notebook defines a CNN with:
- 2 convolutional layers.
- Batch normalization after each convolution.
- Max pooling layers for downsampling.
- A final fully connected classifier with 10 output classes.

## Results

The notebook records training cost and validation accuracy for each epoch and visualizes both on a shared plot. 
The included plots show that the model reached a validation accuracy above 87% and learns progressively over the training run.

## How to Run

1. Clone the repository.
2. Install the required packages.
3. Open `FashionMNISTProject.ipynb` in Jupyter Notebook or JupyterLab.
4. Run all cells in order.

The notebook is written as a step-by-step lab-style workflow, so it is best executed from top to bottom without skipping cells.

## License
Distributed under the MIT License. See [LICENSE](https://github.com/jsharonjr/FashionMNIST-classification-PyTorch/blob/main/LICENSE) for more information.
