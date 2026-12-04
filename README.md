# Image Classification Using Artificial Neural Networks (ANN)

## Project Overview

This project demonstrates the implementation of Artificial Neural Networks (ANN) using TensorFlow and Keras for image classification tasks.

Two datasets are explored:
1. Fashion-MNIST – Classification of clothing images into 10 categories.
2. Handwritten Digits – Recognition of handwritten digits from 0 to 9.

The project covers data preprocessing, normalization, neural network architecture, model training, and evaluation.

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab / Jupyter Notebook

## Project 1: Fashion-MNIST Classification

### Dataset Overview

Fashion-MNIST is a dataset of grayscale clothing images.

- Training images: 60,000
- Testing images: 10,000
- Image dimensions: 28 × 28 pixels
- Number of classes: 10

### Image Categories

1. T-shirt / Top
2. Trouser
3. Pullover
4. Dress
5. Coat
6. Sandal
7. Shirt
8. Sneaker
9. Bag
10. Ankle Boot

### Data Preprocessing

- Loaded the Fashion-MNIST dataset using TensorFlow Keras.
- Normalized pixel values by dividing by 255.
- Used Flatten to convert 28 × 28 images into 784 input features.

### ANN Architecture

Built a Sequential Neural Network consisting of:

| Layer | Configuration |
|---|---|
| Flatten | 28 × 28 to 784 features |
| Dense Layer 1 | 128 neurons, ReLU |
| Dense Layer 2 | 64 neurons, ReLU |
| Output Layer | 10 neurons, Softmax |

### Model Configuration

- Optimizer: Adam
- Loss Function: Sparse Categorical Crossentropy
- Metric: Accuracy
- Epochs: 30
- Batch Size: 32

### Model Performance

| Metric | Result |
|---|---:|
| Test Accuracy | 88.31% |
| Test Loss | 0.4526 |

---

## Project 2: Handwritten Digit Recognition

### Dataset Overview

Used the Scikit-learn Digits dataset to recognize handwritten digits from 0 to 9.

- Total images: 1,797
- Image dimensions: 8 × 8 pixels
- Input features: 64
- Number of classes: 10 (digits 0–9)

### Data Preprocessing

- Loaded the Digits dataset using Scikit-learn.
- Separated input features and target labels.
- Normalized pixel values by dividing by 16.
- Split the dataset into training and testing sets using an 80:20 ratio.
- Used random_state = 100 for reproducibility.

### ANN Architecture

Built a Sequential Neural Network consisting of:

| Layer | Configuration |
|---|---|
| Input | 64 features |
| Dense Layer 1 | 128 neurons, ReLU |
| Dense Layer 2 | 64 neurons, ReLU |
| Output Layer | 10 neurons, Softmax |

### Model Configuration

- Optimizer: Adam
- Loss Function: Sparse Categorical Crossentropy
- Metric: Accuracy
- Epochs: 15
- Batch Size: 32

### Model Performance

| Metric | Result |
|---|---:|
| Test Accuracy | 97.50% |
| Test Loss | 0.0973 |

---

## How to Run the Project

1. Clone the repository:

   ```bash
   git clone https://github.com/ankithasanganaboina-dotcom/Image-Classification-Using-ANN.git
   ```

2. Install the required libraries:

   ```bash
   pip install tensorflow numpy matplotlib scikit-learn
   ```

3. Open the notebook in Google Colab or Jupyter Notebook.

4. Run the notebook cells sequentially.

5. The Fashion-MNIST dataset is loaded through TensorFlow Keras, and the Digits dataset is loaded through Scikit-learn.

## Project File

- `ANN_Handson.ipynb` – Notebook containing both ANN implementations, data preprocessing, model training, and evaluation.

## Conclusion

Implemented Artificial Neural Networks for two image classification tasks using TensorFlow and Keras.

The Fashion-MNIST model achieved 88.31% test accuracy, while the handwritten digit recognition model achieved 97.50% test accuracy.

This project demonstrates practical understanding of neural network architecture, data normalization, model training, and multi-class image classification.
