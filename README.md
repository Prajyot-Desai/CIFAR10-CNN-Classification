# CIFAR-10 Image Classification using CNN

A deep learning project that implements a Convolutional Neural Network (CNN) using PyTorch to classify images from the CIFAR-10 dataset into 10 different categories.

## Project Overview

The CIFAR-10 dataset consists of 60,000 colour images belonging to 10 different classes. The objective is to train a CNN model to recognize and classify these objects.

## Dataset

- **Dataset:** CIFAR-10
- **Training images:** 50,000
- **Testing images:** 10,000
- **Image dimensions:** 32 × 32 pixels
- **Colour channels:** RGB
- **Number of classes:** 10

Classes: Airplane, Automobile, Bird, Cat, Deer, Dog, Frog, Horse, Ship and Truck.

The original training dataset was divided into:
- 45,000 training images
- 5,000 validation images

The separate test dataset containing 10,000 images was used for final evaluation.

## Model Architecture

The CNN consists of three convolutional layers followed by fully connected layers.

| Layer | Configuration |
|---|---|
| Conv2D 1 | 3 → 32 channels |
| ReLU | Activation |
| Max Pooling | 2 × 2 |
| Conv2D 2 | 32 → 64 channels |
| ReLU | Activation |
| Max Pooling | 2 × 2 |
| Conv2D 3 | 64 → 128 channels |
| ReLU | Activation |
| Max Pooling | 2 × 2 |
| Fully Connected 1 | 2048 → 256 |
| ReLU | Activation |
| Output Layer | 256 → 10 |

## Technologies Used

- Python
- PyTorch
- Torchvision
- NumPy
- Matplotlib
- Jupyter Notebook

## Implementation

1. Load the CIFAR-10 dataset.
2. Convert images into tensors and normalize them.
3. Split the training dataset into training and validation sets.
4. Build the CNN architecture.
5. Train the model for 10 epochs.
6. Calculate validation loss after each epoch.
7. Visualize training and validation loss.
8. Evaluate the model using the test dataset.

## Results

| Metric | Result |
|---|---:|
| Training Epochs | 10 |
| Test Accuracy | **74.73%** |

### Training and Validation Loss

The graph below compares training loss and validation loss across 10 epochs.

![Training and Validation Loss](training_validation_loss.png)

The training loss generally decreased, while validation loss started increasing after reaching its lowest value around epoch 2. This indicates that the model may have experienced overfitting.

## Repository Structure

```text
CIFAR10-CNN-Classification/
│
├── CNN_for_CIFAR10.ipynb
├── training_validation_loss.png
├── README.md
└── .gitignore
```

## How to Run

Clone the repository:

```bash
git clone https://github.com/Prajyot-Desai/CIFAR10-CNN-Classification.git
```

Navigate to the project directory:

```bash
cd CIFAR10-CNN-Classification
```

Install the required libraries:

```bash
pip install torch torchvision matplotlib numpy jupyter
```

Launch Jupyter Notebook:

```bash
jupyter notebook CNN_for_CIFAR10.ipynb
```

Run the notebook cells to train and evaluate the model.

## Learning Outcomes

- Understanding CNN architecture and convolutional layers.
- Working with image datasets using PyTorch.
- Understanding forward propagation and backpropagation.
- Implementing training and validation loops.
- Monitoring loss and identifying overfitting.
- Evaluating a classification model using test accuracy.

## Author

Prajyot Desai
