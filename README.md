# CIFAR-10 Image Classification using CNN

A deep learning project that uses a **Convolutional Neural Network (CNN)** built with PyTorch to classify images from the CIFAR-10 dataset into 10 different categories.

## 📌 Project Overview

The CIFAR-10 dataset contains 60,000 colour images belonging to 10 classes. The objective is to train a CNN that can identify these objects from their images.

## 📂 Dataset

- **Dataset:** CIFAR-10
- **Training images:** 50,000
- **Testing images:** 10,000
- **Image dimensions:** 32 × 32 pixels
- **Colour channels:** RGB
- **Number of classes:** 10

Classes:
`Airplane`, `Automobile`, `Bird`, `Cat`, `Deer`, `Dog`, `Frog`, `Horse`, `Ship`, `Truck`

The original training dataset was split into:
- 45,000 training images
- 5,000 validation images

The separate 10,000-image test dataset was used for final evaluation.

## 🧠 Model Architecture

The CNN consists of three convolutional blocks followed by fully connected layers.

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

## ⚙️ Technologies Used

- Python
- PyTorch
- Torchvision
- NumPy
- Matplotlib
- Jupyter Notebook

## 🚀 Project Workflow

1. Load the CIFAR-10 dataset.
2. Convert images into tensors and normalize them.
3. Split the training dataset into training and validation sets.
4. Build the CNN architecture.
5. Train the model over 10 epochs.
6. Evaluate validation loss after every epoch.
7. Plot training and validation loss.
8. Evaluate the trained model on the test dataset.

## 📊 Results

| Metric | Result |
|---|---:|
| Epochs | 10 |
| Test Accuracy | **74.73%** |

### Training and Validation

The training loss generally decreased during training. However, validation loss reached its lowest value around the second epoch and increased afterwards, suggesting that the model experienced **overfitting**.

## 📁 Repository Structure

```text
CIFAR10-CNN-Classification/
│
├── CNN_for_CIFAR10.ipynb
├── README.md
└── .gitignore
```

## ▶️ How to Run

1. Clone this repository:

```bash
git clone https://github.com/Prajyot-Desai/CIFAR10-CNN-Classification.git
```

2. Navigate into the project directory:

```bash
cd CIFAR10-CNN-Classification
```

3. Install the required libraries:

```bash
pip install torch torchvision matplotlib numpy jupyter
```

4. Open the notebook:

```bash
jupyter notebook CNN_for_CIFAR10.ipynb
```

5. Run the notebook cells to train and evaluate the model.

## 🎯 Learning Outcomes

- Understanding CNN architecture and convolutional layers.
- Working with image datasets using PyTorch.
- Understanding forward propagation and backpropagation.
- Implementing training and validation loops.
- Monitoring loss and identifying overfitting.
- Evaluating a classification model using test accuracy.

---

**Built as a hands-on deep learning project while learning CNNs and PyTorch.**
